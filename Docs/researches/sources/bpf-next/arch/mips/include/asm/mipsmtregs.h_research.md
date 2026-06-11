# Research: sources/bpf-next/arch/mips/include/asm/mipsmtregs.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mipsmtregs.h`
Purpose: comprehensive CP0/GPR accessor and bitfield header for MIPS MT/VPE/TC registers. Important content includes C and assembly register access macros, field encodings for MVP/VPE/TC registers, helpers like `core_nvpes()`, `dvpe()/evpe()`, `dmt()/emt()`, `ehb()`, `mftc0/mttc0`, `mftgpr/mttgpr`, and convenience accessors for targeted VPE/TC state; dependencies are `asm/mipsregs.h`, ISA-specific assembler macro support, and `instruction_hazard()`. Integration is the low-level control surface for enabling/disabling VPEs/threads and manipulating other-thread state; risk is very high sensitivity to ISA level, assembler support, and ordering/barrier correctness.
