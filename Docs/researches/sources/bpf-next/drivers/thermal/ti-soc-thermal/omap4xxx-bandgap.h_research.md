# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4xxx-bandgap.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4xxx-bandgap.h`
- Purpose: register/bit/threshold definitions for OMAP4430 and OMAP4460/4470.
- Important symbols: offsets like `OMAP4430_TEMP_SENSOR_CTRL_OFFSET`, `OMAP4460_BGAP_CTRL_OFFSET`; masks for temp-off, EOCZ, thresholds, counters, and status; ADC bounds `13..107` for 4430 and `530..932` for 4460; threshold codes such as `OMAP4460_T_HOT=800`.
- Dependencies: consumed by OMAP4 thermal data tables and generic TI bandgap logic.
- Integration role: hardware constants layer separating SoC-specific register semantics from reusable driver code.
- Risks: comments document tight TRM-based ADC bounds to avoid bogus shutdowns; code using these constants must not extrapolate outside them.
- Study notes: OMAP4470 is implicitly treated as OMAP4460-compatible in this header.
