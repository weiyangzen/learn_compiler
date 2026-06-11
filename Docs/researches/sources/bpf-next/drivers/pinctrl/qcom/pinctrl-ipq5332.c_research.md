# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5332.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5332.c`
- Purpose: pinctrl/TLMM description for IPQ5332 with 53 GPIOs and multiplexing for BLSP buses, PCIe0/1/2, audio primary/secondary paths, QDSS A/B trace lanes, WCI/XFEM, WSI, and PTA/debug signals.
- Important symbols/configuration: `PINGROUP()` again uses the standard recent TLMM offsets and per-pin interrupt metadata; `enum ipq5332_functions` includes multiple closely related function names (`audio_pri`, `audio_pri0`, `audio_pri1`, etc.) that map different clock/data roles; `ipq5332_pinctrl` declares `ngpios = 53`.
- Dependencies/integration: built on `pinctrl-msm.h`, hooked into the kernel through `msm_pinctrl_probe()`, DT compatible `qcom,ipq5332-tlmm`.
- Risks: several function-group arrays visibly duplicate the same GPIO name twice (`audio_pri0_groups`, `audio_pri1_groups`, `audio_sec0_groups`, `audio_sec1_groups`), so consumers of those arrays must tolerate duplicates. The mux table is dense around GPIOs 29-52, where audio, BLSP, PCIe, WSI, and QDSS overlap.
- Study notes: this part splits trace lanes into two distinct banks (`qdss_tracedata_a` on mid pins, `qdss_tracedata_b` on higher pins) and mixes wireless coexistence pins (`wci_*`, `xfem`, `pta`) directly into the TLMM matrix.
