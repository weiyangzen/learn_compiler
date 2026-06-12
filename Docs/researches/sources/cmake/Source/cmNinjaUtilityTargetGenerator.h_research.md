# Research: sources/cmake/Source/cmNinjaUtilityTargetGenerator.h

## Purpose

`cmNinjaUtilityTargetGenerator.h` declares the Ninja generator subclass used for utility and global targets. Unlike `cmNinjaNormalTargetGenerator`, this class does not link final binaries; it exists to package custom commands, phony outputs, and target-level ordering into a minimal target generator that still fits the common `cmNinjaTargetGenerator` interface.

## Important APIs and Data Structures

The header defines `class cmNinjaUtilityTargetGenerator : public cmNinjaTargetGenerator` with:

- constructor/destructor
- public override `Generate(std::string const& config)`
- private helper `WriteUtilBuildStatements(config, fileConfig)`

No additional data members are introduced, which is significant: utility-target generation is expressed entirely through base-class services plus one helper method.

## Control Flow

The API suggests a two-stage workflow:

1. `Generate` determines the relevant configuration/file-configuration combinations
2. `WriteUtilBuildStatements` emits the actual command and phony edges for each selected pair

Because there are no stored members, the class is meant to be stateless across calls beyond what the base class already maintains.

## Dependencies

The header depends only on `cmNinjaTargetGenerator` and a forward declaration of `cmGeneratorTarget`. That keeps the utility-target generator lightweight and indicates that all richer dependencies live in the implementation file.

## Integration Points

This class is selected by `cmNinjaTargetGenerator::New` for `UTILITY` and `GLOBAL_TARGET` types. It participates in the same polymorphic target-generation pipeline as normal targets, which means callers do not need a separate code path for utility targets; they simply ask the selected generator to `Generate`.

## Risks

The minimal declaration hides complexity in the implementation, but it also means subclass-specific extension points are limited. If future utility-target behavior needs persistent per-target state, the current "no extra members" design will have to change. The single private helper also signals that configuration handling and custom-command aggregation are tightly coupled, so refactors must preserve that sequencing.

## Test/Build Signals

Header-level validation is straightforward: the subclass must satisfy the base `Generate` contract and be constructible through the shared factory. Functional tests should focus on utility/global targets with and without custom commands, especially across multi-config setups, because that is the behavior this interface exists to enable.
