# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/regs.h

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/regs.h`
- Purpose: central ASIC register map and bitfield macro library for SGE, memory controllers, TPI, TP, RAT, CSPI/ESPI, ULP, PL, MC5, and PCI config blocks.
- Important symbols/configuration: address macros `A_*`, field encoders/decoders `S_*`, `M_*`, `V_*`, `G_*`, and one-bit flags `F_*`; this file supplies virtually every MMIO constant used by `cxgb2.c`, `sge.c`, `espi.c`, and related hardware modules.
- Dependencies/integration: it is the shared low-level ABI for all cxgb hardware-facing code in this subset, especially direct `readl()`/`writel()` call sites.
- Risks/study notes: the file is dense and macro-heavy with many similarly named fields across blocks; there is no type separation between register families, so accidental cross-use is possible and hard to detect.
