# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Kconfig

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Kconfig`
- Purpose: enables the second-generation X-Gene Ethernet platform driver.
- Important symbols/config: `NET_XGENE_V2` is a tristate gated by `ARCH_XGENE || COMPILE_TEST`; module name is documented as `xgene-enet-v2`.
- Dependencies/integration: narrower than the older X-Gene driver, with no explicit `select PHYLIB` here even though the code uses phylib interfaces.
- Risks/study notes: good signal that this variant is platform-specific and intended to be build-testable outside native hardware.
