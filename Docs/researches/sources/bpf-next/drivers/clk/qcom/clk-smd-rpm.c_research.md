# Research: sources/bpf-next/drivers/clk/qcom/clk-smd-rpm.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-smd-rpm.c`
Purpose: Qualcomm RPM-over-SMD clock controller for older platforms that talk to RPM through the SMD transport. It is structurally similar to `clk-rpm.c` but encodes requests in `struct clk_smd_rpm_req` and also bootstraps interconnect-managed clocks.

Important symbols/configuration:
- `struct clk_smd_rpm` mirrors the legacy RPM model: RPM resource type/key/ID, `active_only`, `branch`, `peer`, `enabled`, cached `rate`.
- Macro families such as `DEFINE_CLK_SMD_RPM`, `DEFINE_CLK_SMD_RPM_BRANCH`, `DEFINE_CLK_SMD_RPM_XO_BUFFER_PINCTRL` generate many paired clock definitions, including pinctrl-controlled XO buffer variants.
- `clk_smd_rpm_prepare()/unprepare()/set_rate()` aggregate peer votes exactly like `clk-rpm.c`, with branch clocks collapsing to 0/1.
- `clk_smd_rpm_enable_scaling()` sends enable requests to the RPM misc clock resource to turn on scaling support.
- `struct rpm_smd_clk_desc` includes `icc_clks`, `num_icc_clks`, and `scaling_before_handover` to coordinate with interconnect initialization.

Dependencies/integration:
- Uses `linux/soc/qcom/smd-rpm.h` transport/API and DT binding `qcom,rpmcc.h`.
- Probe order matters: optionally enable scaling, hand off all clock resources, hand off interconnect bootstrap clocks, then enable scaling if deferred, register clocks, and finally instantiate `"icc_smd_rpm"` platform device.
- The many SoC-specific arrays are the clock-provider ABI for DT consumers.

Risks:
- Static global `rpmcc_smd_rpm` and mutable static clock objects make driver state effectively singleton-style.
- Duplicate macro instantiations for names like `cnoc`/`snoc` rely on prefixed internal symbol names; readable but easy to mis-edit.
- Interconnect bootstrap is best-effort: failure to register `icc_smd_rpm` logs an error but leaves clocks registered.
- As with `clk-rpm.c`, rollback after a failed sleep vote only restores the active vote.

Study notes:
- Compared with `clk-rpm.c`, the extra design point is interconnect handoff; these clocks are not just ordinary leaf clocks.
- QDSS, XO buffer, bus, and branch definitions mainly differ by RPM key/resource type, not by control flow.
