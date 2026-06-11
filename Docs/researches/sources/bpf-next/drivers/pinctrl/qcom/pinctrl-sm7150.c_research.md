# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm7150.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm7150.c`
- Purpose: SM7150 TLMM driver with tile-aware register description. It maps pads, mux functions, wake IRQs, and a small amount of SoC-specific interrupt behavior into the common MSM pinctrl framework.
- Important symbols/config: `sm7150_tiles[]` and the `NORTH/SOUTH/WEST` enum introduce tiled addressing metadata carried in each `PINGROUP`. `SDC_QDSD_PINGROUP` and `UFS_RESET` handle special non-GPIO pins. `sm7150_tlmm` enables `.wakeirq_dual_edge_errata = true` and sets `.tiles`/`.ntiles`.
- Dependencies: `pinctrl-msm.h` for the common Qualcomm core and `linux/pinctrl/pinctrl.h` for pinctrl definitions. The driver also uses `msm_pinctrl_dev_pm_ops`, so suspend/resume behavior is delegated to the shared MSM implementation.
- Integration role: matches `qcom,sm7150-tlmm`, registers a normal `platform_driver`, and passes all SoC data to `msm_pinctrl_probe()`. DT users depend on the exact function/group naming in this file.
- Risks: many pins are heavily oversubscribed, for example `gpio63` is shared across `tsif1_en`, `mdp_vsync0..3`, `tgu_ch0`, and `qdss_cti`; board DTS must choose mutually compatible functions. The dual-edge wakeirq errata flag means interrupt semantics are hardware-sensitive. As with other TLMM files, repeated names in group arrays and dense designated initializers make accidental drift easy.
- Study notes: the tile field is the main difference from simpler TLMM drivers; when tracing register offsets, look at both group index and `.tile`, not only `REG_SIZE * id`.
