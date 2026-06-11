# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy-2ph-1-0.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy-2ph-1-0.c`
Purpose: Hardware-ops implementation for Qualcomm 2-phase CSIPHY v1.0, handling reset, settle timing, lane enable/disable, and IRQ clearing.

Important symbols/configuration: `csiphy_get_lane_mask()` includes clock lane plus active data lanes; `csiphy_settle_cnt_calc()` derives HS settle counter from MIPI link frequency and timer clock; `csiphy_lanes_enable()` programs init/wakeup timing, power config, combo mode reset state, per-lane settle count, and interrupt masks/clears; `csiphy_isr()` clears per-lane interrupt status and toggles global IRQ command.

Dependencies/integration: Consumed through `struct csiphy_hw_ops` from the CAMSS CSIPHY common layer; relies on `csiphy_config` lane map and externally computed/available `timer_clk_rate`.

Risks: If link frequency is unavailable, settle count becomes 0 and hardware runs with default/minimal timing. Lane programming iterates data lanes plus clock lane and assumes valid `lane_cfg->data[i].pos` numbering.

Study notes: This file is focused purely on PHY electrical/low-level timing setup; media graph and format concerns live in CSID/common layers above it.
