# Research: sources/bpf-next/drivers/mfd/mxs-lradc.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mxs-lradc.c`
- i.MX23/i.MX28 LRADC parent driver: enables the LRADC clock, interprets `fsl,lradc-touchscreen-wires` to decide whether to expose touchscreen support, copies the parent MEM resource into static child resource tables, and registers ADC and optionally touchscreen MFD children.
- Integration depends on SoC-specific IRQ layouts and the shared `struct mxs_lradc` from public headers. Risks/study notes: resource tables are static globals mutated at probe time, so multi-instance behavior would be fragile, and touchscreen support changes `buffer_vchans` policy based solely on the DT wire-count property.
