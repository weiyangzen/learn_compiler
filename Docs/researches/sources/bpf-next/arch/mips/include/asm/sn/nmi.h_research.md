# Research: sources/bpf-next/arch/mips/include/asm/sn/nmi.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/nmi.h`
- Purpose: defines the non-maskable interrupt mailbox format plus register-save layout for SGI SN systems.
- Important symbols: `nmi_t`, `NMI_MAGIC`, assembly offsets, and `struct reg_struct` with explicit offset macros `R0_OFF` through `NMISR_OFF`.
- Integration: shared by kernel and PROM/NMI handlers to communicate callback requests and to interpret saved register frames in low memory.
- Risks/study notes: layout is doubly ABI-sensitive because both C and assembly consume it. The complement-call-address scheme mirrors `launch.h` and exists to guard against spurious interrupts.
