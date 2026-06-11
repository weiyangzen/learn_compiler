# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_resources.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_resources.c`
Implements low-level resource helpers for ICC bandwidth voting, OPP rate selection, power-domain enable/disable, and named clock enable/disable via the platform clock tables. `iris_set_icc_bw()` clamps to per-path min/max and suppresses small changes with `BW_THRESHOLD`; `iris_get_clk_by_type()` resolves abstract clock IDs into the bulk-acquired DT clock list. This file is a glue layer used by probe and VPU power code; key risk is string-based matching of `"video-mem"` and clock IDs, which makes configuration mistakes runtime-only.
