# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_rtr_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_rtr_regs.h`
`TPC5_RTR` defines the router/interconnect control surface for TPC5: arbitration knobs, debug counters, split coefficients/timeouts, address-range filters, regulator, and scrambling. Dependencies are limited to inclusion in driver code that knows register field encodings. Risks/study notes: spelling anomalies persist (`WPLIT_*`), reinforcing that generated symbol names are stable ABI identifiers even if cosmetically wrong.
