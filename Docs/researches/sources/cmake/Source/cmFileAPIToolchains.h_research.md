# Research: sources/cmake/Source/cmFileAPIToolchains.h

## Purpose
This header declares the File API toolchains dump entry point used to generate JSON metadata about configured language toolchains.

## Important APIs/Data Structures
- `cmFileAPIToolchainsDump(cmFileAPI& fileAPI, unsigned int version)` is the sole declaration.
- The interface exposes a `Json::Value` result and forwards `cmFileAPI` by reference.

## Control Flow
- The header itself has no control flow.
- Runtime execution starts when File API dispatch code calls the declared function implemented in `cmFileAPIToolchains.cxx`.

## Dependencies
- Includes `cmConfigure.h` and `cm3p/json/value.h`.
- Uses a forward declaration for `cmFileAPI` to avoid unnecessary include coupling.

## Integration Points
- Acts as the narrow interface between File API object dispatch logic and the toolchains serialization backend.
- Any code that registers or invokes the `toolchains` object kind depends on this declaration.

## Risks
- The interface does not encode supported schema versions, so caller and callee must stay synchronized conventionally.
- Declaration and implementation drift would cause compile or link failures.

## Test/Build Signals
- Build verification is signature and linkage correctness.
- Functional verification comes from File API toolchains tests that indirectly exercise this entry point.
