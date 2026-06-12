# Research: sources/gcc/gcc/config/default-c.cc

## Purpose
Provides the fallback C-family target hook table initializer used when a target does not supply a specialized C-family implementation object.

## Important APIs/Data Structures
- `struct gcc_targetcm targetcm = TARGETCM_INITIALIZER;` is the only exported object.
- The file comment documents an important contract: target-specific hook-related macros should go into `tm_c.h` rather than dragging in `tm.h` or `tm_p.h`.

## Control Flow
There is no runtime logic. The translation unit exists to instantiate the default hook table object at link time.

## Dependencies
- `c-family/c-target.h` and `c-family/c-target-def.h` provide the `gcc_targetcm` type and initializer macro.
- Uses only core GCC headers needed to compile the definition.

## Integration Points
- Linked into targets that do not override C-family hooks with a custom `targetcm`.
- Serves as the baseline that files like `darwin-c.cc` replace with a target-specific initializer.

## Risks
- Very low local complexity, but the file must remain intentionally minimal so it does not accidentally depend on target macros unavailable in generic builds.
- If a target needs custom hooks and still links this object, behavior will silently remain generic.

## Test/Build Signals
- Build signal only: the file should compile and provide a default `targetcm`.
- Behavioral validation happens indirectly when a target without a custom C-family implementation uses the generic hooks successfully.
