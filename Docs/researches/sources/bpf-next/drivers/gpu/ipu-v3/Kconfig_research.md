# Research: sources/bpf-next/drivers/gpu/ipu-v3/Kconfig

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/Kconfig`
- Declares `CONFIG_IMX_IPUV3_CORE` as the build gate for the i.MX5/i.MX6 IPUv3 core driver family.
- Depends on `SOC_IMX5 || SOC_IMX6Q || COMPILE_TEST`, plus `DRM || !DRM` to avoid an invalid built-in IPU core when DRM is modular.
- Selects `BITREVERSE`, `GENERIC_IRQ_CHIP`, and `GENERIC_ALLOCATOR` when DRM is enabled; this reflects dependencies used by rotation/format code and IRQ domain setup.
