# Research: sources/gcc/libffi/src/arm/internal.h

## Purpose
This private header defines ARM backend return-type codes and static-trampoline geometry. It is the small shared constants file that keeps the C and assembly halves of the ARM backend synchronized.

## Important APIs/Data Structures
Important constants are `ARM_TYPE_VFP_S`, `ARM_TYPE_VFP_D`, `ARM_TYPE_VFP_N`, `ARM_TYPE_INT64`, `ARM_TYPE_INT`, `ARM_TYPE_VOID`, and `ARM_TYPE_STRUCT`. When static trampolines are enabled it also defines `ARM_TRAMP_MAP_SHIFT`, `ARM_TRAMP_MAP_SIZE`, and `ARM_TRAMP_SIZE`.

## Control Flow
There is no runtime flow here; the header simply exposes constants. The only conditional logic is whether static trampoline constants should be defined when `FFI_EXEC_STATIC_TRAMP` is enabled.

## Dependencies
It depends on configure-time `FFI_EXEC_STATIC_TRAMP` and is consumed by `src/arm/ffi.c`, `src/arm/sysv.S`, and `src/arm/sysv_msvc_arm32.S`. The constants have meaning only because those files all interpret them the same way.

## Integration Points
`ffi_prep_cif_machdep` in the C backend emits these type codes, and the assembly return tables in the ARM stubs decode them. The static trampoline constants also have to agree with the assembly definitions of `trampoline_code_table`.

## Risks
This is a classic C/assembly synchronization boundary. If the numeric order of `ARM_TYPE_*` changes without updating jump tables in both assembly dialects, return-value publication will fail immediately.

## Test/Build Signals
The practical signal is correct return handling across all ARM scalar, VFP, and struct cases. Static-trampoline builds are an additional signal that the map and entry sizes defined here still match the assembly table layout.
