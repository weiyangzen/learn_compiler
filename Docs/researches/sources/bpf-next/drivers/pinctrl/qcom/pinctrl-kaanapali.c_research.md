# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-kaanapali.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-kaanapali.c`
- Purpose: very large TLMM description for the Kaanapali SoC, modeling 218 GPIO groups plus dedicated `UFS_RESET` and `SDC2_*` pins, with support for regular GPIO muxing, eGPIO mode, wake IRQ routing, and a broad peripheral/display/camera/debug pin matrix.
- Important symbols/configuration: `PINGROUP()` exposes 12 mux slots and adds eGPIO fields plus wakeup-specific interrupt bits; `SDC_QDSD_PINGROUP()` and `UFS_RESET()` define special non-standard pin groups; `kaanapali_groups[]` uses designated indices for every pin and intentionally includes dummy groups to keep pin/group IDs aligned; `kaanapali_pdc_map[]` provides explicit GPIO-to-PDC wakeirq mappings; `kaanapali_tlmm.egpio_func = 11`.
- Dependencies/integration: uses `pinctrl-msm.h`/`msm_pinctrl_probe()` plus `wakeirq_map` support from the MSM pinctrl core. Compatible string is `qcom,kaanapali-tlmm`.
- Risks: this file is almost entirely declarative data, but the scale makes it fragile: dummy groups, eGPIO-only groups, wakeirq mappings, and special UFS/SDC pins all have to stay index-synchronized. Many pins expose both normal GPIO and `egpio` mode, which is a semantic distinction specific to this SoC family.
- Study notes: this is the richest example in the set for advanced TLMM features. It demonstrates how Qualcomm encodes eGPIO presence, fixed-function non-GPIO pads, and external wake routing in the same driver without custom probe logic.
