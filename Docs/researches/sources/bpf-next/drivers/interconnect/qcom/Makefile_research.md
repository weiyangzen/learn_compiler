# Research: sources/bpf-next/drivers/interconnect/qcom/Makefile

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/Makefile`
- Purpose: build map for Qualcomm ICC common code, BCM voter support, SMD RPM helpers, RPMh helpers, and a large set of SoC topology objects.
- Important symbols/configuration: umbrella library `interconnect_qcom.o` only includes `icc-common.o`; other SoC objects are separate modules/objects selected per config. `icc-smd-rpm.o` is a composite of `smd-rpm.o icc-rpm.o icc-rpm-clocks.o`.
- Dependencies/integration: mirrors the Kconfig split between SMD RPM, RPMh, BCM voter, and individual SoC topology descriptions.
- Risks/study notes: object naming is inconsistent but conventional for kernel Makefiles; verifying which common backend a given SoC uses requires cross-reading Kconfig and this file.
