# Research: sources/bpf-next/arch/microblaze/include/asm/entry.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/entry.h`
Purpose: declarations used by low-level exception/syscall entry code. It exposes per-CPU entry variables (`KSP`, `KM`, `ENTRY_SP`, `R11_SAVE`, `CURRENT_SAVE`) and `do_notify_resume()`. Integration role: assembly/C handshake for trap entry.
