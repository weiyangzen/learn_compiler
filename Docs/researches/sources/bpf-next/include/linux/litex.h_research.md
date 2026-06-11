# Research: sources/bpf-next/include/linux/litex.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/litex.h`
- Purpose: helper accessors for LiteX CSR registers, especially split logical CSRs laid out across multiple 32-bit physical subregisters.
- Important symbols: `_write_litex_subregister`, `_read_litex_subregister`, typed read/write helpers for 8/16/32/64-bit values.
- Dependencies/integration: built on `readl/writel`, endian conversion helpers, and `__iomem`; intended for LiteX drivers talking to LiteX-generated SoCs.
- Risks/study notes: 64-bit accesses assume LiteX’s enforced 32-bit CSR bus layout and fixed subregister ordering (high half then low half on write, same order on read); pointer arithmetic on `void __iomem *` is kernel-style GNU C.
