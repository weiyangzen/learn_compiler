# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.h`
- Purpose: public interface for the small port-layer entry points in `mcdi_port.c`.
- Important symbols: prototypes for capability readout, MAC fault check, and port probe/remove; depends only on `net_driver.h` for `struct efx_nic`.
- Integration/risk/study: this is a narrow boundary header; no policy or state, just exposes the port lifecycle hooks used elsewhere in the driver.
