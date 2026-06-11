# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6375.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6375.c`
- Purpose: Qualcomm SM6375 TLMM pinctrl driver. It is almost entirely declarative: pin descriptors, mux-function tables, per-pin group metadata, and wakeirq routing, then a thin `platform_driver` that calls `msm_pinctrl_probe()`.
- Important symbols/config: `PINGROUP`, `SDC_PINGROUP`, and `UFS_RESET` encode register layout and bit positions for normal GPIOs, SDC pins, and UFS reset. `sm6375_pins[]` defines GPIO 0-155 plus special pins 156-163. `sm6375_groups[]` is the authoritative mux map. `sm6375_mpm_map[]` connects GPIOs to MPM wake IRQs. `sm6375_tlmm` sets `.ngpios = 157`.
- Dependencies: Linux platform/of/module infrastructure and Qualcomm shared core in `pinctrl-msm.h`; the file relies on helper macros like `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, and the generic `msm_pinctrl_probe()`.
- Integration role: binds to `qcom,sm6375-tlmm`, registers early via `arch_initcall`, and supplies the SoC-specific TLMM description consumed by the generic MSM pinctrl core and DT pinctrl clients.
- Risks: this is large, hand-maintained table code, so off-by-one and copy/paste mistakes are the main failure mode. There are visible repeated group entries such as `nav_pps_groups`, `qup12_groups`, and `qup14_groups`; they may be intentional for multi-signal placement, but they make review harder. Many group indices are explicit dummy entries to preserve index alignment, so edits must keep pin/group numbering synchronized.
- Study notes: compare `gpio_groups[]`, `sm6375_functions[]`, and `sm6375_groups[]` together; the file’s real behavior is the intersection of those three tables, not the enum alone.
