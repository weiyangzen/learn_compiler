# Research: sources/gcc/libffi/src/powerpc/internal.h

## Purpose
This internal header defines PowerPC static-trampoline mapping constants used when `FFI_EXEC_STATIC_TRAMP` is enabled.

## Important APIs/data structures
- `PPC_TRAMP_MAP_SHIFT`
- `PPC_TRAMP_MAP_SIZE`
- `PPC_TRAMP_SIZE` when `__PCREL__` selects the shorter PC-relative trampoline form

## Control flow
There is no runtime control flow. The header only exposes compile-time constants under `FFI_EXEC_STATIC_TRAMP`. The map size is fixed at 64 KiB, and trampoline size switches between 24-byte PC-relative and 40-byte non-PC-relative forms.

## Dependencies
- Included by PowerPC closure assembly sources, especially `linux64_closure.S` and `ppc_closure.S`.
- Dependent on `FFI_EXEC_STATIC_TRAMP` and `__PCREL__` build configuration.

## Integration points
- `trampoline_code_table` emitters use these constants to align the code table and choose repeat counts.
- Any C helper that reports trampoline geometry, or any mapper that pairs writable and executable trampoline views, depends on these exact values.

## Risks
- If the constants drift from the actual emitted trampoline instructions, static trampolines will compute wrong slot counts or wrong field offsets.
- The values are intentionally private and assembly-facing; changing them has cross-file impact despite the header's small size.

## Test/build signals
- Presence of `FFI_EXEC_STATIC_TRAMP`-guarded definitions signals optional support for static executable trampoline tables.
- The corresponding assembly files reference the same macros, so build failures would surface quickly if the constants were removed or renamed.
