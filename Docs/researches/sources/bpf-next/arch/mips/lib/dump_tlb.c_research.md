# Research: sources/bpf-next/arch/mips/lib/dump_tlb.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/dump_tlb.c`
Purpose: debug dump of R4x00-style TLB contents and relevant registers.

Important symbols/configuration: `dump_tlb_regs()`, `dump_tlb_all()`, internal `dump_tlb()`, helper `msk2str()`. Handles guestid, MMID, XPA, RI/XI, HTW fields, and skips invalid/unused entries.

Dependencies/integration: depends on rich CPU feature flags and direct CP0/TLB operations; used for diagnostics only.

Risks: invasive low-level register walking; must restore saved TLB-related registers on exit.

Study notes: useful for understanding MIPS TLB encoding, especially guestid/xpa handling.
