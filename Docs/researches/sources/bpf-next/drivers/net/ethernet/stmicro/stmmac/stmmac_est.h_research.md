# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_est.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_est.h`
Purpose: EST register layout and bitfield definitions shared by EST configuration and IRQ code. Important symbols are `EST_*` offsets/masks, including the GMAC-vs-XGMAC PTOV/BTRL field differences and GCL access control bits. It is consumed by `stmmac_est.c` and referenced indirectly through `hwif.c` register-offset setup. Risks/study notes: the `EST_SZ_CAP_HBFQ_MASK(val)` macro is dynamic and easy to misuse; this header is the low-level contract for EST indirect accesses.
