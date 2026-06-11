# Research: sources/bpf-next/include/dt-bindings/clock/omap5.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/omap5.h`
Purpose: OMAP5 equivalent of the OMAP4 `clkctrl` index map. It defines offset-to-index macros and module-specific indices across MPU/DSP/ABE/L3/L4/EMIF/IVA/DSS/GPU/L3INIT/WKUPAON plus a separate secure-clock offset range. Integration role is the same: DTS and clock driver tables agree on register-derived indices instead of raw register addresses. Risk/study note: close similarity to OMAP4 makes copy/paste mistakes plausible, especially around renamed blocks (`L3_MAIN_2_GPMC`, `DMA_CRYPTO`, SATA, USB OTG SS).
