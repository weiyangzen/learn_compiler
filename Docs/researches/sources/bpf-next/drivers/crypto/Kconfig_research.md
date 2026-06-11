# Research: sources/bpf-next/drivers/crypto/Kconfig

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/Kconfig`
- Purpose: Top-level hardware crypto configuration menu, including SoC/offload drivers, helper submenus, and algorithm-selection policy.
- Important symbols/config: `menuconfig CRYPTO_HW`; extensive `config CRYPTO_DEV_*` entries with `depends on` and `select`; nested sub-sources for vendor directories like `allwinner`, `caam`, `intel`, `xilinx`.
- Dependencies: Kconfig dependency system and arch/feature symbols such as `ARCH_SUNXI`, `S390`, `PCI`, `HAS_IOMEM`, `PM`.
- Integration role: controls which hardware crypto drivers and subfeatures exist in the build, including the Allwinner drivers covered later in this manifest.
- Risks/study notes: `select` chains are significant for ABI/build behavior because they silently pull algorithm backends; some options default `y` or `m`, so platform enablement may happen automatically.
