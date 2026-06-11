# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-apq8084.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-apq8084.h`
Purpose: Qualcomm GCC reset bindings for APQ8084 with a flat list of block control resets (`*_BCR`) and restart lines. Important symbols span NOCs, BLSP serial engines, USB/PCIe/UFS/SATA, multimedia, and subsystem restart entries. Dependencies/integration: consumed by the GCC driver and DTS reset specifiers using one global GCC namespace. Risks/study notes: `*_BCR` and `*_RESTART` share one numeric space; callers must understand whether a reset is a local block reset or full subsystem restart.
