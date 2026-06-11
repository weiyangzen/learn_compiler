# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-npi.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-npi.h`
- Purpose: helper API for NPI interface discovery and enablement.
- Important symbols: extern `__cvmx_helper_npi_probe`, `__cvmx_helper_npi_enable`; `__cvmx_helper_npi_enumerate` is aliased to probe.
- Dependencies/integration: generic helper code can treat NPI as one possible interface mode and delegate probing/enabling here.
- Risks/study notes: no link-get/set declarations, suggesting NPI is configured differently from Ethernet-style interfaces.
