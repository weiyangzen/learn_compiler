# Research: sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7280.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7280.h`
- SC7280 LPASS core CC header for digital PLL outputs, core/LPM/ext-if/ext-MCLK clocks, SysNoC mport, and one LPASS core GDSC.
- Compared with SC7180 it has a cleaner single-domain layout and explicit `*_CLK_SRC` entries. Main risk is confusing external interface bit clocks with external master clocks during DT wiring.
