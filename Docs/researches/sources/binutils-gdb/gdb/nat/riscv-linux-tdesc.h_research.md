# Research: sources/binutils-gdb/gdb/nat/riscv-linux-tdesc.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/riscv-linux-tdesc.h`
Purpose: minimal declaration of the RISC-V Linux feature probe. Important contract: `riscv_linux_read_features (int tid)` determines XLEN/FLEN for one LWP. Integration: bridges native ptrace probing to arch-specific description selection. Risk/study note: all semantics live in the `.c` file; callers must already have a valid stopped thread ID.
