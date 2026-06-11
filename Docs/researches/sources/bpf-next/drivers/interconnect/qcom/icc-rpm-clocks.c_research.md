# Research: sources/bpf-next/drivers/interconnect/qcom/icc-rpm-clocks.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm-clocks.c`
- Purpose: exports constant `rpm_clk_resource` descriptors for common Qualcomm RPM-controlled bus/branch clocks.
- Important symbols/configuration: defines resources like `aggre1_clk`, `bimc_clk`, `bus_0_clk`, `qup_clk`, plus branch-clock variants with `branch = true`.
- Dependencies/integration: consumed by Qualcomm SMD RPM topology files/backends through `icc-rpm.h` declarations.
- Risks/study notes: pure data/ABI glue; resource type and ID values must match RPM firmware expectations.
