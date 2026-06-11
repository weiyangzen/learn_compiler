# Research: sources/binutils-gdb/gdb/amd64-sol2-tdep.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-sol2-tdep.c`
Purpose: Solaris/AMD64 OSABI support for gregset layout, signal-context discovery, and shared-library conventions.

Important symbols/configuration:
- `amd64_sol2_gregset_reg_offset` maps Solaris `gregset_t` to GDB register order.
- `amd64_sol2_mcontext_addr` recovers `ucontext_t` from `(%rsp + 8)` and then applies a fixed `+72` offset to `mcontext_t`.
- `amd64_sol2_init_abi` installs gregset sizes, sigtramp hooks via `sol2_sigtramp_p`, sigcontext mapping, and SVR4 solib ops.

Dependencies/integration:
- Builds on `amd64_init_abi` and `sol2_init_abi`.
- Registered for Solaris OSABI in `INIT_GDB_FILE`.

Risks:
- Like other OSABI files, this relies on fixed libc/kernel frame layout assumptions.

Study notes:
- Solaris support here is compact; most behavior comes from shared AMD64 and generic Solaris helpers.
