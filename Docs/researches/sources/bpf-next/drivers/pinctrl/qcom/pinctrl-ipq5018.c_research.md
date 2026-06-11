# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5018.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5018.c`
- Purpose: table-driven TLMM pinctrl driver for the IPQ5018 SoC, exposing 47 GPIO-capable pins plus per-pin mux, pull, drive-strength, OE, and interrupt metadata to the Qualcomm MSM pinctrl core.
- Important symbols/configuration: `PINGROUP()` hardcodes the newer Qualcomm TLMM register layout with `REG_SIZE 0x1000`; `enum ipq5018_functions` is the mux ID source for `MSM_PIN_FUNCTION()` entries; `ipq5018_groups[]` is the authoritative pin-to-function mux matrix; `ipq5018_pinctrl` sets `ngpios = 47`.
- Dependencies/integration: depends on `pinctrl-msm.h` macros/structs and delegates all runtime behavior to `msm_pinctrl_probe()`. Device-tree binding is `qcom,ipq5018-tlmm`; registration is via `arch_initcall`.
- Risks: correctness is entirely data-table driven, so enum/function/group ordering must stay synchronized. Several group lists contain duplicate pin strings (for example `audio_rxmclk_groups`, `audio_txmclk_groups`), which is visible data duplication and easy to mishandle in future edits. `_` dummy mux slots rely on the trailing `msm_mux__` sentinel.
- Study notes: low GPIO count, strong emphasis on BLSP, QDSS, PCIe wake/clk, audio, WCI/XFEM, and SDC/QSPI multiplexing. This file is a good baseline for the “modern Qualcomm TLMM” pattern used by later IPQ drivers.
