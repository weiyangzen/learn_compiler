# Research: sources/cmake/Source/cmNinjaTypes.h

## Purpose

`cmNinjaTypes.h` defines the small shared vocabulary used by CMake's Ninja generators. Instead of spreading raw `std::vector<std::string>` and `std::map<std::string, std::string>` usage across the backend, it names the canonical dependency and variable containers and provides lightweight classes representing a Ninja rule and a Ninja build edge.

## Important APIs and Data Structures

The file defines:

- `enum cmNinjaTargetDepends` with `DependOnTargetArtifact` and `DependOnTargetOrdering`, used to distinguish artifact dependencies from phony ordering dependencies when appending target edges
- `using cmNinjaDeps = std::vector<std::string>` for ordered output/dependency lists
- `using cmNinjaVars = std::map<std::string, std::string>` for rule/build variable bindings

`cmNinjaRule` models a Ninja `rule` stanza. Important fields are:

- `Name`
- `Command`
- `Description`
- `Comment`
- depfile fields `DepFile` and `DepType`
- response-file fields `RspFile` and `RspContent`
- `Restat`
- `Generator`

`cmNinjaBuild` models a Ninja `build` edge. It carries:

- `Rule`
- output partitions: `Outputs`, `ImplicitOuts`, `WorkDirOuts`
- dependency partitions: `ExplicitDeps`, `ImplicitDeps`, `OrderOnlyDeps`
- bound variables in `Variables`
- optional `RspFile`

The constructors allow creation with just the rule or name, matching how most generator code assembles these objects incrementally.

## Control Flow

This header does not contain procedural logic, but it strongly shapes control flow elsewhere. Generator code typically:

1. constructs `cmNinjaRule` or `cmNinjaBuild`
2. populates the relevant output/dependency partitions
3. sets variable bindings and optional response-file metadata
4. passes the object to `cmGlobalNinjaGenerator::AddRule` or `WriteBuild`

The explicit separation between `ExplicitDeps`, `ImplicitDeps`, and `OrderOnlyDeps` mirrors Ninja syntax and prevents later writers from needing to reinterpret mixed dependency lists.

## Dependencies

The file depends only on standard library containers/strings and `cmConfigure.h`, which keeps it broadly usable across the generator codebase. Its minimal dependency footprint is intentional because many generator files include it transitively.

## Integration Points

`cmNinjaRule` and `cmNinjaBuild` are the common payload types exchanged between `cmNinjaTargetGenerator`, `cmNinjaNormalTargetGenerator`, `cmNinjaUtilityTargetGenerator`, and `cmGlobalNinjaGenerator`. Any code that defines compiler rules, link rules, phony targets, or custom command edges uses these types. `cmNinjaTargetDepends` also coordinates dependency semantics between local and global generator helpers.

## Risks

These types are simple, so the main risk is semantic drift rather than algorithmic bugs. If code populates the wrong dependency partition or assumes fields like `RspFile`, `Restat`, or `Generator` have defaults with stronger meaning than they do, Ninja output can become subtly wrong. Because the types are thin wrappers rather than validating builders, correctness depends entirely on callers using the right fields consistently.

## Test/Build Signals

Signals are indirect: correct placement of dependencies in generated Ninja files, correct response-file and depfile emission, and correct phony/order-only semantics all rely on these structures being filled properly. Any broad regression in generated rule or build syntax across the Ninja backend often traces back to misuse of the abstractions defined here.
