# Research: sources/gcc/gcc/config/rs6000/sysv4le.h

## Purpose
This header is a narrow override layer for little-endian SysV4 PowerPC targets. It changes the default target mode established by the broader SysV4 configuration so that little-endian builds become the default rather than an opt-in variant.

## Important APIs/Data Structures
- `TARGET_DEFAULT` is reset to `MASK_LITTLE_ENDIAN`.
- `DEFAULT_ASM_ENDIAN` is changed from the big-endian default to `" -mlittle"`.
- `MULTILIB_DEFAULTS` becomes `{ "mlittle", "mcall-sysv" }`.
- `LINUX64_DEFAULT_ABI_ELFv2` marks powerpc64 little-endian Linux as defaulting to ELFv2 ABI.
- `MUSL_DYNAMIC_LINKER_E` is overridden with `ENDIAN_SELECT("","le","le")` so musl loader naming carries the little-endian suffix.

## Control Flow
There is no runtime logic. The file relies entirely on preprocessor replacement of macros that are expected to have been defined by the main SysV4 configuration. Its control flow is therefore "last definition wins": include this header after the generic SysV4 layer and the target flips to little-endian defaults.

## Dependencies
- The file depends on `sysv4.h`-style definitions already existing, especially `ENDIAN_SELECT`, `TARGET_DEFAULT`, and the surrounding driver spec logic that consumes these macros.
- `LINUX64_DEFAULT_ABI_ELFv2` assumes the wider rs6000 Linux configuration recognizes that marker.

## Integration Points
- It integrates by overriding the defaults that the GCC driver, assembler spec, multilib selection, and dynamic linker naming use for PowerPC SysV4 builds.
- The file is especially relevant when the same backend supports both endian variants and needs the multilib baseline to point at little-endian artifacts.

## Risks
- Because the file is tiny, the main risk is forgetting that it only works as an override layer. If include order changes, the intended little-endian defaults can be lost.
- The ELFv2 and musl loader overrides are easy to miss when updating Linux ABI behavior elsewhere.

## Test/Build Signals
- Successful builds should default to `-mlittle` semantics without requiring an explicit user flag.
- Multilib selection should resolve to the `mlittle`/`mcall-sysv` default set.
- For musl targets, the dynamic linker path should pick the `le`-suffixed form rather than the big-endian default.
