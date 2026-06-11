# Research: sources/binutils-gdb/gdb/hppa-linux-nat.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-linux-nat.c`
- Purpose: native GNU/Linux HPPA register access layer using `ptrace` and core-file gregset/fpregset conversion helpers.
- Important symbols: `hppa_linux_nat_target` overrides `fetch_registers`/`store_registers`; `u_offsets[]` maps GDB regnums to `PTRACE_PEEKUSER/POKEUSER` offsets; `greg_map[]` maps ELF core gregset order to GDB regnums.
- ABI/configuration: register offsets come from `hppa-linux-offsets.h`; floating-point registers are treated as paired 32-bit halves inside `fpregset_t`; `linux_target` is set to this target in `INIT_GDB_FILE`.
- Dependencies/integration: tied to Linux `ptrace`, `/proc`/ELF gregset layouts, `linux_nat_target`, `inf-ptrace`, and `hppa-tdep` register numbering.
- Risks: `fetch_register`/`store_register` read/write `int`, so correctness depends on the native kernel/user ABI being the expected 32-bit HPPA layout; unsupported regs map to offset `0` via `-1` sentinel handling and rely on `gdbarch_cannot_fetch/store_register`.
- Study notes: this is native-only transport glue; the policy for which registers exist and what they mean lives in `hppa-tdep.c` and `hppa-linux-tdep.c`.
