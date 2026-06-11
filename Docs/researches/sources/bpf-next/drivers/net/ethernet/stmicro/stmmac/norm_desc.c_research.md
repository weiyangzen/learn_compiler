# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/norm_desc.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/norm_desc.c`
Purpose: normal descriptor implementation for older STMMAC hardware, covering basic TX/RX completion/error decoding, descriptor init/release, checksum/timestamp flags, ring dumps, and address programming. Important symbols are `ndesc_ops` and the helpers that manipulate `TDES*`/`RDES*` fields. It depends on `common.h` and `descs_com.h`, and `hwif.c` selects it when enhanced descriptors are not requested. Risks/study notes: this is the simplest descriptor path but still depends on correct chain-vs-ring helpers from `descs_com.h`; unlike XGMAC descriptors, TX ownership ordering here is simpler and lacks the stronger barrier pattern used in newer code.
