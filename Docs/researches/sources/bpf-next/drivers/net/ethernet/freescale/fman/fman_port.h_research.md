# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_port.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_port.h`
Purpose: public FMan port API and frame-error flag aliases. Important symbols: `FM_PORT_FRM_ERR_*` macros map port-visible errors onto FD status bits from `fman.h`; parameter carriers are `fman_port_rx_params`, `fman_port_non_rx_params`, `union fman_port_specific_params`, and `fman_port_params`. Dependencies/integration: consumers configure a probed `struct fman_port` through `fman_port_config()`, optional buffer-prefix tuning, then `fman_port_init()`, and can later query QMan channel/hash/timestamp offsets. Risks/study notes: header exposes only opaque `struct fman_port`; most behavior is determined indirectly through types/macros defined in other FMan headers.
