# Research: sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.h

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.h`
- Purpose: internal prototypes for ACPM PMIC helpers.
- Important API: read/write/update plus bulk read/write functions parameterized by ACPM channel, PMIC type/register/channel, and data buffers.
- Integration role: wired into ACPM core ops setup in `exynos-acpm.c`.
