# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-sgmii.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-sgmii.h`
- Purpose: helper API for SGMII interface probe/enable/link management.
- Important symbols: extern `__cvmx_helper_sgmii_probe`, `__cvmx_helper_sgmii_enumerate`, `__cvmx_helper_sgmii_enable`, `__cvmx_helper_sgmii_link_get`, `__cvmx_helper_sgmii_link_set`.
- Dependencies/integration: mirrors the generic helper interface contract for SGMII-mode ports.
- Risks/study notes: unlike RGMII/NPI, enumeration is a distinct extern rather than a macro alias, implying platform/family-specific logic may differ between counting and probing.
