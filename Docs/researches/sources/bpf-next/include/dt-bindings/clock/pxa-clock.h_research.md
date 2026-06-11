# Research: sources/bpf-next/include/dt-bindings/clock/pxa-clock.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/pxa-clock.h`
Purpose: simple PXA2xx/PXA3xx-era clock ID enumeration for DT consumers. Symbols are a flat list of peripheral and functional clocks (`CLK_I2C`, `CLK_MMC`, `CLK_USB`, etc.) terminated by `CLK_MAX`, with `CLK_NONE` as an explicit null-like entry. Integration: PXA clock drivers can expose a small integer namespace without offset math or subdomains. Risk/study note: names reflect multiple SoC generations (`PXA300_GCU`, `PXA320_GCU`), so not every ID necessarily exists on every chip variant.
