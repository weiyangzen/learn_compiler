# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-rgmii.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-rgmii.h`
- Purpose: helper API for RGMII/GMII/MII probing, enablement, loopback, and link state synchronization.
- Important symbols: extern `__cvmx_helper_rgmii_probe`, `cvmx_helper_rgmii_internal_loopback`, `__cvmx_helper_rgmii_enable`, `__cvmx_helper_rgmii_link_get`, `__cvmx_helper_rgmii_link_set`; enumerate is aliased to probe.
- Dependencies/integration: link APIs use `union cvmx_helper_link_info`; generic helper dispatch will route RGMII-mode interfaces here.
- Risks/study notes: comments stress that `link_set()` must match the PHY-negotiated state from `link_get()`, so it is a MAC-side sync step, not PHY autoneg control.
