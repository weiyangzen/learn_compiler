# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.h

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.h`
- Purpose: small public header for misc/platform support.
- Important symbols/config: LED/CPLD offsets and bit definitions (`DSAF_LED_*`, `MAC_SFP_PORT_OFFSET`), plus prototypes for `hns_misc_op_get()` and `hns_dsaf_find_platform_device()`.
- Dependencies/integration: included where platform-specific helpers are needed, especially DSAF core and MAC code.
- Risks/study notes: despite its size, these constants are part of the board-control ABI with `hns_dsaf_misc.c`; mismatches would break LED or SFP handling.
