# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8996.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8996.c`
- Purpose: SoC-specific Qualcomm TLMM pinctrl description for `msm8996`, wiring Linux pinctrl/gpio requests to register offsets, mux options, and wake IRQ routing.
- Important symbols/config: `PINGROUP()` defines per-GPIO register layout with `REG_SIZE 0x1000`, fixed mux/pull/drive/IRQ bit positions, and 10 mux slots per pin; `SDC_QDSD_PINGROUP()` models non-GPIO SD controller pins with no mux/IRQ fields. `msm8996_pins` exposes GPIO `0..149` plus dedicated SDC pins `150..156`.
- Data model: `enum msm8996_functions` is the mux ID space; `gpio_groups[]` and the many `*_groups[]` arrays map logical functions to pin names; `msm8996_functions[]` publishes the functions to the common core; `msm8996_groups[]` is the authoritative mux matrix.
- Dependencies/integration: depends on shared `pinctrl-msm.h` types/macros and `msm_pinctrl_probe()`. The driver binds to DT compatible `qcom,msm8996-pinctrl` and registers via `arch_initcall`.
- Wake/ABI relevance: `msm8996_mpm_map[]` hard-codes GPIO-to-MPM wakeirq mapping; pin names, group names, and the DT compatible string are the visible interface other kernel subsystems and device trees consume.
- Risks/study notes: tables are large and hand-maintained, so enum/function/group ordering drift is the main maintenance hazard. Several pins expose many overlapping debug/test functions (`qdss_*`, `atest_*`, `dac_calib*`), so checking conflicts means reading both the `*_groups[]` lists and the corresponding `PINGROUP()` row.
