# Research: sources/bpf-next/drivers/accel/habanalabs/Kconfig

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/Kconfig`
- Purpose: build-time enablement for HabanaLabs accelerator driver and optional NVMe direct-I/O feature.
- Key symbols/config: `CONFIG_DRM_ACCEL_HABANALABS`, optional `CONFIG_HL_HLDIO`, strong x86/PCI dependencies, and multiple subsystem selects.
- Dependencies/integration: controls the top-level Habana Makefile and optional `common/hldio.o`.
- Risks/study notes: `HL_HLDIO` documents operational constraints directly in Kconfig, especially PCI P2P DMA and IOMMU passthrough assumptions.
