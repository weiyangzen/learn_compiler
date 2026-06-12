# Research: sources/cmake/Source/CPack/cmCPackGeneratorFactory.h

## Purpose
This header declares the factory/registry used to enumerate and instantiate CPack generators by name.

## Important APIs/Data Structures
- `NewGenerator(std::string const& name)` is the primary construction API.
- `RegisterGenerator(...)` adds a name, description, and factory callback.
- `CreateGeneratorCall` is the callback type, returning raw `cmCPackGenerator*` for wrapping into `std::unique_ptr`.
- `DescriptionsMap` and `t_GeneratorCreatorsMap` hold descriptions and constructors keyed by generator name.
- `SetLogger` injects the `cmCPackLog` instance that new generators will receive.

## Control Flow
- The constructor is responsible for seeding the registry.
- Consumers query `GetGeneratorsList()` to discover available generators, then call `NewGenerator()` for one concrete instance.
- Logger assignment is factory-scoped rather than generator-scoped, so every constructed generator inherits the same logging sink.

## Dependencies
- Forward-declares `cmCPackGenerator` and `cmCPackLog`, keeping the header lightweight.
- Includes `cmCPackConfigure.h`, indicating some registry behavior depends on build configuration macros.

## Integration Points
- Serves as the central glue between user-selected generator names and concrete subclasses created through each class's type macro.
- The separation between descriptions and constructor map supports both introspection and instantiation.

## Risks
- The raw function-pointer factory type is simple but inflexible; richer construction needs must be layered elsewhere.
- The logger pointer is nullable, so callers must set it before use if they expect generator diagnostics to work consistently.

## Test/Build Signals
- This header is a stable compile-time contract for any code that wants to list or instantiate CPack generators.
- Changes to callback signature or map types would ripple broadly, making this interface a useful regression boundary.
