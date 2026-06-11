# Research: sources/bpf-next/arch/mips/include/asm/sn/intr.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/intr.h`
- Purpose: interrupt helper macros and fixed interrupt-level assignments for SGI hub-based systems.
- Important symbols: `LOCAL_HUB_SEND_INTR`, `LOCAL_HUB_CLR_INTR`, remote equivalents, and hard-coded interrupt numbers for reschedule/call/TLB/debug/error sources.
- Integration: used by low-level interrupt/IPI code to manipulate hub interrupt pending registers reliably.
- Risks/study notes: clear macros intentionally force a readback to avoid losing interrupts due to posted writes; that ordering detail is the main behavioral content here.
