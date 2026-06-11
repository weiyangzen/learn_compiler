# Research: sources/bpf-next/drivers/spmi/Kconfig

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/Kconfig`
Purpose: Kconfig menu for the SPMI subsystem and controller driver selection.

Important symbols/configuration:
- Top-level `menuconfig SPMI` enables the subsystem.
- Controller options: `SPMI_APPLE`, `SPMI_HISI3670`, `SPMI_MSM_PMIC_ARB`, `SPMI_MTK_PMIF`.
- Dependency signals include `ARCH_*`, `COMPILE_TEST`, `HAS_IOMEM`, and `IRQ_DOMAIN_HIERARCHY`.

Dependencies:
- Build-time only; ties architecture families to their controller implementations.
- `SPMI_MSM_PMIC_ARB` defaults on `ARCH_QCOM`.

Integration role:
- Determines which objects from `drivers/spmi/Makefile` are built and which controller backends become available.

Risks:
- Minimal logic here; the main study point is that interrupt-domain capable controllers explicitly select `IRQ_DOMAIN_HIERARCHY`, hinting at nested IRQ handling in their implementations.

Study notes:
- This file is the high-level map of supported controller families in this subset.
- `COMPILE_TEST` makes these drivers available for non-native build coverage.
