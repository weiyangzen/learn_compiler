# Research: sources/binutils-gdb/gdb/sh-netbsd-tdep.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sh-netbsd-tdep.c`
Purpose: NetBSD/OpenBSD OSABI layer for SH corefile/register mapping and solib setup.

Important symbols: `regmap` maps ptrace/core register offsets to SH register numbers; `shnbsd_init_abi` stores the map and gregset size into `sh_gdbarch_tdep` and installs SVR4 ILP32 solib ops; `INIT_GDB_FILE` registers both NetBSD and OpenBSD OSABIs.

Dependencies: `sh-tdep.h`, `netbsd-tdep.h`, `solib-svr4.h`, `gdbarch.h`.

Integration role: augments generic SH architecture with BSD-specific core register layout and shared-library conventions.

Risks: only general registers are mapped in visible code; OpenBSD reuses the same initialization wholesale, so divergence between the two kernels would require later adjustment.

Study notes: compare the register offsets here with Linux’s tables to see how OSABI layers customize corefile interpretation.
