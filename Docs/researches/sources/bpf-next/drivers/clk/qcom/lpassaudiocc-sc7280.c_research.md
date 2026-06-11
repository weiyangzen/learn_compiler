# Research: sources/bpf-next/drivers/clk/qcom/lpassaudiocc-sc7280.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpassaudiocc-sc7280.c`
- Purpose: combined LPASS audio CC, AON CC, reset, and limited LPASS CC support for SC7280/QCM6490, with separate platform drivers in one file.
- Important symbols: two PLL domains are modeled (`lpass_audio_cc_pll` as Zonda, `lpass_aon_cc_pll` as Lucid), with many derived RCG/divider/branch clocks for external MCLK, RX/TX MCLK, codec memory, and audio HM. `lpass_audio_cc_reset_sc7280_desc` exposes soundwire resets separately.
- Dependencies: heavy use of QCOM clock framework, runtime PM, PM clocks, alpha PLL helpers, GDSCs, reset maps, and multiple DT binding headers.
- Integration role: `lpass_audio_cc_sc7280_probe()` either registers only resets for `qcm6490-lpassaudiocc` via `qcom_cc_probe_by_index()` or powers up, maps, programs the audio PLL, writes extra PLL-setting registers (`0x4`, `0x8`), registers audio clocks, then separately registers reset resources from MMIO index 1. `lpass_aon_cc_sc7280_probe()` similarly handles either a special ADSP PIL mode path or full AON PLL/clock registration.
- Risks: `lpass_audio_cc_sc7280_regmap_config` is a mutable global reused by both drivers and several probe paths; that is common in older QCOM drivers but sensitive to multiple instances. The ADSP PIL mode branch swaps from an AON-only descriptor to `lpass_cc_sc7280_desc`, so binding choice and DT properties materially change what resources are registered.
- Study notes: this is one of the denser files in the set and worth reading alongside the binding docs because multiple logical controllers share code, register config, and PM setup.
