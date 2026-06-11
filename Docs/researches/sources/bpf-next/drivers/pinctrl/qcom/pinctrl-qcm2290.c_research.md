# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcm2290.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcm2290.c`
- Purpose: TLMM description for `qcm2290`, adding explicit extended-GPIO support on top of the usual Qualcomm mux/IRQ tables.
- Important symbols/config: `PINGROUP()` includes `egpio_enable = 12` and `egpio_present = 11`; `qcm2290_pinctrl.egpio_func = 9` marks mux slot 9 as the `egpio` function. `SDC_QDSD_PINGROUP()` models SDC1/SDC2 dedicated pins; `UFS_RESET()` exists as a helper but is not used in the visible group table.
- Data model: `qcm2290_pins` covers GPIO `0..126` plus SDC pins `127..133`; `ngpios = 127`. The indexed `qcm2290_groups[]` comment explains that dummy groups preserve 1:1 index alignment with pin descriptors, which matters for the common core.
- Dependencies/integration: uses `pinctrl-msm.h`, binds to `qcom,qcm2290-tlmm`, and passes `qcm2290_functions`, `qcm2290_groups`, and `qcm2290_mpm_map` into `msm_pinctrl_probe()`.
- Wake/ABI relevance: `qcm2290_mpm_map[]` is the wake routing table; fixed control offsets for SDC1/SDC2 (`0x84000`, `0x84004`, `0x86000`) and published group names form the externally consumed hardware contract.
- Risks/study notes: this file mixes ordinary GPIO muxing with “fake” egpio-capable pads, so understanding pin availability requires checking both the mux table and whether the pin is in `egpio_groups[]`. The heavy use of dummy `_` slots means the mux-slot index is significant even when many alternatives are absent.
