# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.h`
- Purpose: shared declarations for the PHY/MAC control code.
- Important symbols: `struct efx_mcdi_phy_data` is the cached firmware PHY description and includes ABI-relevant fields such as `flags`, `supported_cap`, `media`, `revision`, and `forced_cap`; the header also exports all link/FEC/module/MAC/stat helper entry points.
- Integration/risk/study: layout matters because the `.c` code memcpy’s firmware payloads directly into fixed-size arrays (`name[20]`, `revision[20]`). This header is the main contract between port-management code and the rest of the driver.
