# Research: sources/bpf-next/drivers/firmware/samsung/Kconfig

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/Kconfig`
- Purpose: enables the Samsung Exynos ACPM mailbox protocol driver.
- Important option: `EXYNOS_ACPM_PROTOCOL`, gated by `ARCH_EXYNOS || COMPILE_TEST` and `MAILBOX`.
- Integration role: this is the feature gate for the ACPM transport plus its PMIC/DVFS helper objects.
- Study notes: no finer-grained suboptions are visible here; ACPM feature surface is all-or-nothing in this subset.
