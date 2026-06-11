# Research: sources/binutils-gdb/gdb/cris-linux-tdep.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cris-linux-tdep.c`
Purpose: CRIS GNU/Linux OS ABI registration and per-architecture ABI setup.

Important symbols/configuration:
- `cris_linux_init_abi()` calls `linux_init_abi(info, gdbarch, 0)`.
- For `tdep->cris_version == 32`, it enables TLS load-module address fetching with `svr4_fetch_objfile_link_map`; comment says threaded debugging is only supported on CRISv32.
- Sets shared-library operations with `set_solib_svr4_ops(gdbarch, make_linux_ilp32_svr4_solib_ops)`.
- `INIT_GDB_FILE(cris_linux_tdep)` registers this init hook for `bfd_arch_cris` + `GDB_OSABI_LINUX`.

Dependencies:
- CRIS target-dependent state (`cris_gdbarch_tdep`), Linux ABI setup helpers, and SVR4 solib backends.

Integration role:
- This is the architecture/OS glue that specializes a generic GDB architecture for Linux-on-CRIS behavior.

Risks:
- Thread/TLS support is gated only on `cris_version == 32`; older variants get a reduced feature set.
- The file is intentionally thin, so most correctness depends on external CRIS/Linux/SVR4 helpers.

Study notes:
- Good entry point for OS ABI registration patterns: fetch tdep, call generic OS init, then layer target-specific overrides.
