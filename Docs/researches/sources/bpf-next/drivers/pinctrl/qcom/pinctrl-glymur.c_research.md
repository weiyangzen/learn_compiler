# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-glymur.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-glymur.c`
- Purpose: Qualcomm TLMM driver for Glymur, with a variant table for `mahua`. It covers a very large GPIO space, egpio support, wake IRQ mapping, and special UFS/SDC handling.
- Important symbols/configuration: `glymur_functions[]`, `glymur_groups[]`, `glymur_pdc_map[]`, `mahua_pdc_map[]`; `PINGROUP()` again provides 12 mux slots including egpio mode, while `UFS_RESET()` and `SDC_QDSD_PINGROUP()` model nonstandard pads. Two `msm_pinctrl_soc_data` instances share the same pins/functions/groups but differ in wakeirq map.
- Dependencies: Standard Linux driver headers, `of_device_get_match_data()` from `<linux/of_device.h>`, `<linux/pinctrl/pinctrl.h>`, and the shared Qualcomm TLMM helpers in `pinctrl-msm.h`.
- Integration role: `glymur_tlmm_probe()` selects SoC data from DT match `.data`, so one driver binary serves both `qcom,glymur-tlmm` and `qcom,mahua-tlmm`.
- Risks: Visible descriptor mismatch: `glymur_pins[]` only defines pins `0..249`, but `glymur_groups[]` also references pin numbers `250..253` for `ufs_reset` and `sdc2_*`. That means the group tables reference pins not present in `npins`, which is a strong correctness risk in the static data. The two wakeirq maps are nearly identical, so maintaining divergence between `glymur_pdc_map` and `mahua_pdc_map` is also easy to get wrong.
- Study notes: This file is essentially a superset TLMM description with variant wakeup routing. Review it in layers: shared pin/function/group data first, then the variant-specific `of_match` table and wakeirq maps. The interesting hardware domains are QUP buses, QDSS GPIO export, USB sideband pads, PCIe clocks, and egpio-only ranges.
