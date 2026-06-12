# Research: sources/cmake/Source/cmNinjaLinkLineComputer.h

## Purpose
Declares the Ninja-specific `cmLinkLineComputer` specialization used to rewrite link references into Ninja-native paths.

## Important APIs/data structures
- Constructor takes `cmOutputConverter*`, `cmStateDirectory const&`, and `cmGlobalNinjaGenerator const*`.
- Copy and assignment are deleted.
- Overrides `std::string ConvertToLinkReference(std::string const& input) const`.
- Holds a private pointer `GG` to the Ninja global generator.

## Control flow
- The only behavioral customization exposed here is link-reference conversion; all other link-line logic remains inherited from the base class.

## Dependencies
- Depends on `cmLinkLineComputer` and forward declarations of Ninja/global output state types.

## Integration points
- Instantiated by Ninja generator code when computing library/linker arguments for that backend.

## Risks
- Because the class is a narrow adapter, any future Ninja-specific link behavior beyond path conversion would require expanding this interface or moving logic elsewhere.

## Test/build signals
- Build signals are successful override binding and deleted-copy enforcement.
- Runtime checks should confirm backend-specific path conversion through the virtual hook.
