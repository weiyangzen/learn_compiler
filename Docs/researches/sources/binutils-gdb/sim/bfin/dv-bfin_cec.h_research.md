# Research: sources/binutils-gdb/sim/bfin/dv-bfin_cec.h

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_cec.h`
Purpose: public constants/API for the CEC model.

Important symbols/configuration: core MMR addresses, IVG numbers/bitmasks, exception vector numbers (`VEC_*`), simulator-private vectors (`VEC_SIM_*`), hardware error codes, and declarations for `cec_exception`, `cec_return`, `cec_cli`, `cec_sti`, privilege queries, and RETI helpers.

Dependencies: `sim-main.h` and consumers such as instruction decode/device code.

Integration role: shared vocabulary for both instruction-side exception generation and device-side interrupt signaling.

Risks: vector constants are critical ABI; mismatches here would corrupt event dispatch globally.

Study notes: useful as the concise map of Blackfin event/exception numbering before diving into `dv-bfin_cec.c`.
