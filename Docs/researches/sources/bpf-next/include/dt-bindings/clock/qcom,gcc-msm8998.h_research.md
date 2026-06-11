# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8998.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8998.h`
- DeviceTree ABI header for MSM8998 GCC; exports numeric IDs for BLSP1/2 QUP/UART, GP/GPLL sources, PCIe, UFS, USB3, GPU/MMSS/HMSS/MSS clocks plus GCC reset lines and GDSCs. Consumers are DT `clocks`, `resets`, and `power-domains` properties interpreted by the matching GCC driver.
- Notable details: very large mixed namespace, legacy-style raw numbering, and a non-obvious include guard (`...COBALT_H`) that aliases the SoC codename. Main risk is accidental renumbering or mixing clock/reset/GDSC namespaces when extending the table; study by subsystem blocks rather than the flat numeric sequence.
