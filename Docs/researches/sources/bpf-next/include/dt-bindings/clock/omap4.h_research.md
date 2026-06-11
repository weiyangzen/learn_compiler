# Research: sources/bpf-next/include/dt-bindings/clock/omap4.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/omap4.h`
Purpose: OMAP4 DT binding constants mapping CM module register offsets to compact clock-control indices. Core symbols are `OMAP4_CLKCTRL_OFFSET`, `OMAP4_CLKCTRL_INDEX(offset)`, the separate secure-domain base `OMAP4_L4_SECURE_CLKCTRL_OFFSET`, and many per-module `*_CLKCTRL` entries for MPU, ABE, L3/L4 buses, USB, MMC, IVA, DSS, GPU, and secure accelerators. Integration: OMAP clock drivers/DTS use these derived indices to address `clkctrl` entries in TI clock data. Risk/study note: values are offset-derived rather than arbitrary IDs, so any consumer must preserve the exact base-offset arithmetic.
