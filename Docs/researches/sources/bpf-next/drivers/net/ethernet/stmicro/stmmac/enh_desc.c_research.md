# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/enh_desc.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/enh_desc.c`
Purpose: enhanced/alternate descriptor implementation for older DWMAC generations, including richer TX/RX error decoding, extended RX/PTP status, descriptor init/release, timestamp handling, and ring display. Important symbols are `enh_desc_ops`, `enh_desc_get_ext_status()`, and the COE decoder `enh_desc_coe_rdes0()`. It depends on `common.h`, `descs_com.h`, and Linux STMMAC descriptor definitions; `hwif.c` selects it when platform data requests enhanced descriptors. Risks/study notes: many counters are updated only on last-segment descriptors, checksum status interpretation is based on hardware-specific bit combinations, and extended status parsing assumes descriptor memory is actually the extended format.
