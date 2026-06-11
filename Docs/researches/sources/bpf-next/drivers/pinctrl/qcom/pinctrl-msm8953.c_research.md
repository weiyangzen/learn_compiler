# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8953.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8953.c`
- Purpose: TLMM database for `msm8953`, structurally similar to `msm8917` but with a different pad count and mux inventory.
- Important symbols: `msm8953_pins` lists 142 GPIOs plus external SD/QDSD pads; `PINGROUP` and `SDC_QDSD_PINGROUP` macros define shared per-group register metadata; `msm8953_pinctrl.ngpios = 142`.
- Function/model tables: `enum msm8953_functions` includes an unusually large `dac_calib0..25` set plus camera, NFC, WSA, WCSS, MI2S, and BLSP routes. `msm8953_functions[]` preserves the enum-to-function-table mapping expected by the core, while `msm8953_groups[]` provides the actual mux slot ordering per GPIO.
- Dependencies: shared Qualcomm pinctrl core via `pinctrl-msm.h`; standard OF/platform/module glue; OF match is only `"qcom,msm8953-pinctrl"`.
- Integration role: this file contributes only data and minimal probe/init boilerplate. The common core interprets the register offsets, pull/drive bits, mux bits, and IRQ wiring from `msm8953_groups[]`.
- Risks/study notes: there is a visible numbering oddity between the pin descriptions and later `qdsd_*`/`sdc*_*_pins` constants, so this file deserves careful review when tracing pad indices. More generally, this SoC has many overlapping audio/debug/calibration alternatives on the same pins, so verifying group arrays against `PINGROUP()` entries is the main reading task.
