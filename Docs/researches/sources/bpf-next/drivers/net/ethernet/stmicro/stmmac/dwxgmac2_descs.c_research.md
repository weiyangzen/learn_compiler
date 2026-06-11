# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_descs.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_descs.c`
Purpose: XGMAC descriptor-format implementation of `struct stmmac_desc_ops` for TX/RX status, timestamp handling, TSO, RSS hash extraction, split-header support, VLAN context descriptors, source-address control, and time-based scheduling descriptors. Important symbols are `dwxgmac210_desc_ops` plus the helpers that encode `des0..des7` using `XGMAC_TDES*`/`XGMAC_RDES*` fields. It depends on Linux endian/bitfield helpers, `common.h`, and `dwxgmac2.h`, and is selected by `hwif.c` for both XGMAC2 and XLGMAC2. Risks/study notes: ownership and `dma_wmb()` ordering are critical for correctness, RX timestamp validity depends on context-descriptor chaining semantics, and many helpers assume descriptor fields are zeroed before reuse.
