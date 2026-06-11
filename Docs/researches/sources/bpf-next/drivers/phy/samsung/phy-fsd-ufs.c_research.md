# Research: sources/bpf-next/drivers/phy/samsung/phy-fsd-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-fsd-ufs.c`
- Purpose: FSD SoC UFS PHY table-only backend.
- Important symbols/config: `fsd_pre_init_cfg`, empty HS/post-HS tables, exported `fsd_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`.
- Integration role: plugs FSD-specific PMU isolation offset, clock list, and lock-status offset into the shared Samsung UFS driver.
- Risks: empty HS/post-HS tables mean all higher-speed behavior relies on generic lock waiting and whatever pre-init already established.
- Study notes: structurally very close to `phy-exynos7-ufs.c`, suggesting related hardware programming models.
