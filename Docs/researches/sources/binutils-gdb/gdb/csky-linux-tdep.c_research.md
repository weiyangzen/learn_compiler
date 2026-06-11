# Research: sources/binutils-gdb/gdb/csky-linux-tdep.c

Source group: `group-000294-fb11f7054b9a`
Grouped report: `Docs/researches/groups/group-000294-fb11f7054b9a_research.md`

## `sources/binutils-gdb/gdb/csky-linux-tdep.c`
Purpose: GNU/Linux CSKY OSABI layer. Adds Linux-specific regset/core-file decoding, shared-library/TLS hooks, and signal trampoline unwinders on top of the generic CSKY architecture backend.

Important symbols/configuration:
- Core-note sizing/macros: `SIZEOF_CSKY_GREGSET`, `SIZEOF_CSKY_FREGSET`, `SIZEOF_CSKY_FREGSET_K4X`.
- Register mapping tables: `csky_gregset_offset[]`, `csky_fregset_offset[]`.
- Regset handlers: `csky_supply_gregset`, `csky_collect_gregset`, `csky_supply_fregset`, `csky_collect_fregset`.
- Signal unwinders: `csky_linux_rt_sigreturn_tramp_frame`, `csky_linux_rt_sigreturn_tramp_frame_kernel_4x` with init helpers for pre-4.x and 4.x kernel layouts.
- `csky_linux_init_abi`: OSABI entry point registering Linux behavior.

Dependencies/integration:
- Depends on generic CSKY register numbering/macros from `csky-tdep.h`.
- Integrates with `linux_init_abi`, `glibc_skip_solib_resolver`, `solib-svr4-linux`, `svr4_fetch_objfile_link_map`, and tramp-frame APIs.
- Installed through `gdbarch_register_osabi (..., GDB_OSABI_LINUX, csky_linux_init_abi)`.

Risks:
- `.reg2` parsing bifurcates on section size; kernel-version-dependent layouts are hardcoded.
- `collect`/`supply` logic uses manual offsets and register-name existence checks; wrong tdesc/register layout can silently mis-map data.
- Signal-frame offsets are ABI/kernel-structure constants, so kernel drift would break unwinding.

Study notes:
- Start with `csky_linux_init_abi`, then inspect regset handlers and the two sigreturn tramp-frame initializers.
- The 400-byte `.reg2` case is the main nontrivial compatibility path.
