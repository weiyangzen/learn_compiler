# Research: sources/binutils-gdb/gdb/amd64-netbsd-nat.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-netbsd-nat.c`
Purpose: NetBSD/amd64 native backend bootstrap, specializing the shared native gregset helpers for NetBSD layouts and compat i386-on-amd64 debugging.

Important symbols/configuration:
- `amd64nbsd32_r_reg_offset` maps NetBSD amd64 `struct reg` slots onto GDB’s i386 register order for 32-bit inferiors.
- `the_amd64_nbsd_nat_target` instantiates `amd64_bsd_nat_target<nbsd_nat_target>`.

Dependencies/integration:
- In `INIT_GDB_FILE`, it sets the shared globals from `amd64-nat.h`, reuses `amd64nbsd_r_reg_offset` from `amd64-netbsd-tdep.c`, and registers the inferior child target.

Risks:
- Cross-file coupling is strong: the native file assumes `amd64nbsd_r_reg_offset` shape and `AMD64_NUM_GREGS` consistency from the tdep side.

Study notes:
- This is almost pure wiring code; the interesting part is the compat-32 offset table.
