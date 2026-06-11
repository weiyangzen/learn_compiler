# Research: sources/bpf-next/drivers/clk/qcom/clk-rpm.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-rpm.c`
Purpose: legacy Qualcomm RPM clock controller driver using `qcom_rpm_write()` against RPM active/sleep state channels. It models paired clocks where a normal clock and an active-only sibling share one RPM resource and must aggregate votes before writing hardware state.

Important symbols/configuration:
- `struct clk_rpm` carries RPM resource ID, optional XO buffer bit offset, `active_only`, cached `rate`, `enabled`, `branch`, and `peer`.
- `struct rpm_cc` owns the exported clock array plus XO buffer aggregation state guarded by `xo_lock`.
- Macro families `DEFINE_CLK_RPM`, `DEFINE_CLK_RPM_XO_BUFFER`, `DEFINE_CLK_RPM_FIXED` generate many static clock instances and paired active-only siblings.
- `clk_rpm_prepare()/unprepare()/set_rate()` implement vote aggregation: active vote is `max(this, peer)`, sleep vote is zeroed for active-only clocks, and `branch` clocks collapse rates to boolean enables.
- `clk_rpm_handoff()` pushes `INT_MAX` votes for most resources during probe to preserve bootloader/vendor state expectations.

Dependencies/integration:
- Depends on common clock framework (`clk_hw`, `clk_ops`), Qualcomm RPM MFD API, DT bindings `qcom-rpm.h` and `qcom,rpmcc.h`.
- Per-SoC descriptors (`rpm_clk_msm8660`, `rpm_clk_apq8064`, `rpm_clk_ipq806x`) map binding indices to the statically defined clocks.
- `rpm_clk_probe()` pulls the parent RPM handle from the parent device, initializes each clock, registers them, then exposes an OF clock provider.

Risks:
- Static clock objects are reused globally; state is mutable and relies on one driver instance per clock set.
- Error rollback in `clk_rpm_prepare()` only restores active vote, not sleep vote symmetry.
- `clk_rpm_set_rate()` updates `r->rate` only after both writes succeed, so failed writes preserve cache but may leave partial RPM state.
- `clk_rpm_handoff()` intentionally skips some IDs (`PLL_4`, `CXO_BUFFERS`); consumers need to understand those exceptions.

Study notes:
- This file is the clearest example of paired vote aggregation across active/sleep states.
- XO buffers are handled differently from rate-based clocks: they manipulate packed bitfields in one shared RPM resource instead of sending rate votes.
