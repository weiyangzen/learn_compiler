# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sc7280.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sc7280.h`
Holds SC7280-specific decode bandwidth, OPP power-domain names, and clock tables consumed by `sc7280_data`. Key symbols are `sc7280_bw_table_dec`, `sc7280_clk_table`, and `sc7280_opp_clk_table`, which must match DT clock/reset/domain names. Integration is purely declarative; study note is that resource naming differences from SM8250 are isolated here, so runtime failures would likely surface as missing clock/domain lookups rather than logic bugs.
