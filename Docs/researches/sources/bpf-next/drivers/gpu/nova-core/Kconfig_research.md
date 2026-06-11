# Research: sources/bpf-next/drivers/gpu/nova-core/Kconfig

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/Kconfig`
- Purpose: build-time enablement for the Rust `nova-core` GPU driver.
- Important configuration: `CONFIG_NOVA_CORE` is `tristate`, requires `64BIT`, `PCI`, and `RUST`, and selects `AUXILIARY_BUS` plus `RUST_FW_LOADER_ABSTRACTIONS`.
- Integration role: limits the driver to 64-bit PCI systems with Rust kernel support; module name is `nova_core`.
- Risks: help text explicitly says work-in-progress and possibly nonfunctional; enabling it may pull in immature infrastructure.
- Study notes: selected Rust firmware loader abstractions explain the heavy firmware-parsing code in this subset.
