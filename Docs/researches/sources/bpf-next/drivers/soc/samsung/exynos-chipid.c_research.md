# Research: sources/bpf-next/drivers/soc/samsung/exynos-chipid.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-chipid.c`
Purpose: Exynos ChipID driver that identifies the SoC/revision, registers it with `soc_device`, and optionally initializes ASV.

Important symbols/configuration: `struct exynos_chipid_variant` describes revision-register layout and whether a dedicated efuse MMIO regmap is needed. `soc_ids[]` maps masked product IDs to names. `exynos_chipid_get_chipid_info()` reads product/revision fields, handling three layout styles: single-register, dual-register, and GS101 efuse-based. `exynos_chipid_probe()` obtains regmap, parses chip info, fills `soc_device_attribute`, registers the SoC, then calls `exynos_asv_init()`.

Dependencies/integration: Syscon or direct MMIO regmap, DT-compatible match data, `soc_device_register`, and ASV support.

Risks/study notes: `exynos_chipid_get_efuse_regmap()` uses a local `regmap_config` whose `max_register` initializer references `reg_config.reg_stride`; that self-reference is unusual but valid in C only if compiler accepts it as designated-init evaluation context. Unknown product IDs fail probe. Actual SoC registration is deferred by the core, as noted in the comment.
