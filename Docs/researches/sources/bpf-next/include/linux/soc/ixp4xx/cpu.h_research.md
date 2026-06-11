# Research: sources/bpf-next/include/linux/soc/ixp4xx/cpu.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ixp4xx/cpu.h`
- Purpose: CPU type and feature-fuse detection helpers for Intel IXP4xx.
- Important symbols: CP15 ID masks/values, feature-register bit definitions, `cpu_is_ixp42x/43x/46x()`, and `cpu_ixp4xx_features(struct regmap *rmap)`.
- Dependencies/integration: depends on `read_cpuid_id()` when `CONFIG_ARCH_IXP4XX` is enabled and on `regmap_read()` for fuse extraction from `IXP4XX_EXP_CNFG2`.
- Risks/study notes: feature register is inverted, and A0 silicon has special-case masking; callers should not cache naive raw values. Compile-time stubs zero everything outside the target arch.
