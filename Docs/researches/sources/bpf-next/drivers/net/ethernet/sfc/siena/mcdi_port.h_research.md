# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.h`
- Purpose: public Siena MCDI port interface for higher driver layers.
- Important symbols: prototypes for `efx_siena_mcdi_mac_check_fault()`, `efx_siena_mcdi_port_probe()`, `efx_siena_mcdi_port_remove()`.
- Dependencies: only `net_driver.h` for `struct efx_nic`.
- Integration role: small boundary header separating generic driver code from Siena port implementation.
- Risks/study notes: no state definitions here; actual behavior lives in `mcdi_port.c` and `mcdi_port_common.c`.
