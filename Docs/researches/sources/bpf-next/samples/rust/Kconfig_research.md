# Research: sources/bpf-next/samples/rust/Kconfig

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/Kconfig`
- Purpose / key symbols: top-level Rust samples menu gated by `RUST`, with individual `SAMPLE_RUST_*` tristates/bools for configfs, misc device, debugfs, DMA, I2C, PCI, platform, USB, auxiliary, SoC, and host programs.
- Dependencies / integration / risks / study notes: integrates Rust sample selection into Kconfig and documents resulting module names; important dependencies are explicit (`PCI`, `DEBUG_FS`, `I2C=y`, `USB = y`, `CONFIGFS_FS`, `AUXILIARY_BUS`, `SOC_BUS`); study note is that several symbols require built-in subsystems (`I2C=y`, `USB = y`) rather than modular dependencies.
