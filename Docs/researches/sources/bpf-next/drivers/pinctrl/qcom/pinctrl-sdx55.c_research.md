# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx55.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx55.c`
- Purpose: Qualcomm SDX55 TLMM pinctrl description; it is almost entirely declarative and feeds `msm_pinctrl_probe()` with pin metadata, mux options, register offsets, and DT match data for `qcom,sdx55-pinctrl`.
- Important symbols/configuration: `PINGROUP` encodes the standard TLMM register stride (`REG_SIZE 0x1000`) and bit layout; `SDC_PINGROUP` handles non-GPIO SD card pins with fixed pull/drive fields; `sdx55_pins`, `sdx55_functions`, `sdx55_groups`, and `sdx55_pinctrl` are the core tables.
- Dependencies/integration: depends on `pinctrl-msm.h` macros/types (`PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `msm_pinctrl_probe`) and Linux platform/OF registration; the driver is registered via `arch_initcall` and `module_exit`.
- Risks: the file is highly table-driven, so wrong group membership or wrong register/bit values silently misroute pins; `qdss_cti_groups` intentionally repeats pins, which is easy to misread during review; there is a visible hole at `sdx55_groups[108]` while special SDC groups start at `[109]`, which is worth double-checking because the comment claims group indices track pin descriptors.
- Study notes: `ngpios = 108` means only `GPIO_0..GPIO_107` are treated as GPIO-capable; there is no wakeirq map here, unlike newer Qualcomm files; many entries are `_` placeholders, so compare per-pin `PINGROUP(...)` rows rather than only the function group arrays.
