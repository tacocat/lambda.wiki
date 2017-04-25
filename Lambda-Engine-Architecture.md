A Lamba game is composed of four key elements: entities, components, behaviors, and systems.

 - **Entities** and **Components** define **what** exists within the game world
 - **Systems** and **Behaviors** define **how** those objects behave and interact

## Entities
An `Entity` is composed of many `Behaviors`. This creates a high level description of what currently exists in the game world.

Example of creating entities:
```java
entities.add(
    new Entity(
        new Renderable(playerGraphic),
        new KeyboardControls(UP_ARROW, LEFT_ARROW, DOWN_ARROW, RIGHT_ARROW),
        new CanPickupItems(),
        new HasScore()
    ),
    new Entity(
        new Renderable(yellowCoinGraphic),
        new PickableItem(PickupEffect.ADD_SCORE),
        new WorthPoints(1)
    ),
    new Entity(
        new Renderable(redCoinGraphic),
        new PickableItem(PickupEffect.ADD_SCORE),
        new WorthPoints(5)
    )
)
```

After setting up our initial entities, we have an easy to grasp picture of what exists in our game. There's a player that moves with the arrow keys and picks up items, and a yellow coin worth 1 point, and a red coin worth 5.

Because an `Entity` object can be freely composed out any `Behaviors`, we can easily create new game mechanics with little additional code. Suppose we wanted a second player, controlled by WASD keys, that has to run away from the first player because they themselves are a pickup worth 25 points.

```java
entities.add(
    new Entity(
        new Renderable(player2Graphic),
        new KeyboardControls(W, A, S, D),
        new PickableItem(PickupEffect.ADD_SCORE),
        new WorthPoints(25)
    )
)
```

## Components
A `Component` is a collection of data. While an `Entity` is a high level description of what's in the game, a `Component` represents the low level, indivisible groups of data.

For example, a Position component would consist of three floats representing an (x,y,z) location, or a Health component might contain an int for current HP and an int for max HP.

The data within a component is defined by a plain object with `public static` properties. Each property is defined as a `DataField<>` with a type, name, and default value.

Defining a component's data:
```java
public class Position {
    public static final DataField<Float> X = DataField.withDefaultValue(0f);
    public static final DataField<Float> Y = DataField.withDefaultValue(0f);
    public static final DataField<Float> Z = DataField.withDefaultValue(0f);
}

public class Health {
    public static final DataField<Integer> HP = DataField.withDefaultValue(100f);
    public static final DataField<Integer> MAX_HP = DataField.withDefaultValue(100f);
}
```

To create a `Component` object, we reference the data descriptor class.

```java
new Component(
    Position.class
)
```

We may also define any initial values during creation. This is done by giving pairs of `DataField` and value.

```java
new Component(
    Position.class,
    Position.X, 50f,
    Position.Z, 100f
)
```

Because we've reduced our game's data to its smallest, indivisible form, we can easily share and reuse data across game objects. Now that we've defined what it means to "have health", we can add HP to any game object (player, car, tree, ui element) without dealing with complex object inheritance trees.

## Behavior

## System