# Research: sources/bpf-next/drivers/firmware/samsung/exynos-acpm.h

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm.h`
- Purpose: internal ACPM transport header.
- Important symbols: `struct acpm_xfer` describing TX/RX buffers and ACPM channel ID, plus `acpm_do_xfer()`.
- Integration role: common contract used by PMIC/DVFS helper files to talk to the ACPM core transport.
