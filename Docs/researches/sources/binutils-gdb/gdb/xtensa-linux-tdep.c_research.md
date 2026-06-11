# Research: sources/binutils-gdb/gdb/xtensa-linux-tdep.c

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/xtensa-linux-tdep.c`
- Purpose: Linux OSABI layer for Xtensa. It adjusts signal-number translation and finalizes Linux-specific `gdbarch` behavior.
- Important symbols: `xtensa_linux_gdb_signal_from_target`, `xtensa_linux_gdb_signal_to_target`, `xtensa_linux_init_abi`, and `gdbarch_register_osabi` in `INIT_GDB_FILE`.
- Dependencies: generic Linux tdep helpers, SVR4 solib support, Xtensa tdep state from `xtensa_gdbarch_tdep`.
- Integration role: trims privileged registers out of the native-visible register file by converting them into pseudo regs, installs Linux ILP32 shared-library ops, and enables TLS lookup with `svr4_fetch_objfile_link_map`.
- Risks: signal mapping is explicitly limited to realtime 32..63; `GDB_SIGNAL_REALTIME_64` is rejected; behavior assumes Xtensa Linux ABI details match current kernel numbering.
