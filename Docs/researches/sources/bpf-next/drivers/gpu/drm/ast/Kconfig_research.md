# Research: sources/bpf-next/drivers/gpu/drm/ast/Kconfig

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/Kconfig`
- Purpose: Kconfig for the PCI AST server-chip DRM driver.
- Important symbols/config: `config DRM_AST`, depends on `DRM && PCI`, selects shmem GEM helpers, KMS helper, and software I2C support.
- Dependencies/integration: aligns with the driver’s use of shmem primary scanout and bit-banged DDC in `ast_ddc.c`.
- Risks/study notes: help text still calls the driver experimental and warns about coexistence with legacy modesetting userspace expectations.
