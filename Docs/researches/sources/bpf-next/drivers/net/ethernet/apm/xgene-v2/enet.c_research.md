# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.c`
- Purpose: basic CSR accessors plus port reset/init sequencing for v2 hardware.
- Important symbols/config: `xge_wr_csr`, `xge_rd_csr`, `xge_port_reset`, `xge_port_init`; reset toggles clocks, soft reset, ECC RAM shutdown, and sets coherent shim bits.
- Dependencies/integration: relies on `struct xge_pdata` from `main.h`, register offsets from `enet.h`, and MAC setup via `xge_mac_init`; `main.c` calls these during probe/open.
- Risks/study notes: `xge_port_init` forces `phy_speed = SPEED_1000` before real link resolution; reset polling has a short fixed retry window and treats `0xffffffff` as the only ready value.
