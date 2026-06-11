# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8660.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8660.h`
Purpose: GCC reset bindings for MSM8660, covering bus fabrics, ADM, RPM, PMIC, USB, GSBI, modem, and security blocks. Important symbols include many fabric-local resets and separate CPU core/system reset lines. Dependencies/integration: one reset namespace for the MSM8660 GCC driver. Risks/study notes: the header is older and bus-heavy; many resets act on interconnect slices rather than peripherals, so integration requires controller-specific knowledge.
