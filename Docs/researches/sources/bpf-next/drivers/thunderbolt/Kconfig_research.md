# Research: sources/bpf-next/drivers/thunderbolt/Kconfig

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/Kconfig`
- Purpose: Kconfig entry point for the Thunderbolt/USB4 subsystem and related optional tooling/tests.
- Important configuration: top-level `USB4` tristate; optional dangerous knobs `USB4_DEBUGFS_WRITE` and `USB4_DEBUGFS_MARGINING`; test options `USB4_KUNIT_TEST` and `USB4_DMA_TEST`.
- Dependencies: base driver depends on `PCI` and selects crypto/hash/nvmem support; debugfs margining depends on both `DEBUG_FS` and write-enabled debugfs.
- Integration role: determines whether the main `thunderbolt` module, debugfs write paths, margining support, unit tests, and DMA test module are built.
- Risks: both debugfs write and margining options are explicitly marked dangerous and unsuitable for production/distro kernels; they expose hardware control surfaces.
- Study notes: help text positions this as unified support for both legacy Thunderbolt and USB4.
