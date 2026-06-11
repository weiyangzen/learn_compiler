# Research: sources/binutils-gdb/sim/common/target-newlib-syscall.h

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/target-newlib-syscall.h`
- Purpose: publishes the numeric syscall constants and table declarations consumed by the generated syscall-map source and potentially by other callback/target code.
- Important symbols: `extern CB_TARGET_DEFS_MAP ..._syscall_map[]` declarations plus `#define TARGET_NEWLIB_*_SYS_*` numeric constants for each supported target family.
- Dependencies: includes `sim/callback.h` solely for `CB_TARGET_DEFS_MAP`.
- Integration role: this header is the ABI catalog for syscall-number translation; `target-newlib-syscall.c` is effectively its data-instantiation companion.
- Risks: the header is large, generated, and easy to desynchronize conceptually from dispatcher support; numeric constants are part of guest ABI and cannot change without breaking binaries or semihosting expectations.
- Study notes: the generic `TARGET_NEWLIB_SYS_*` numbers differ from several target-specific numbers, so callers must choose the right table rather than assume one global numbering.
