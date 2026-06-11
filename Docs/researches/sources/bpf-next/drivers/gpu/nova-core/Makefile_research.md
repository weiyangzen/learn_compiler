# Research: sources/bpf-next/drivers/gpu/nova-core/Makefile

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/Makefile`
- Purpose: minimal build rule for the driver.
- Important configuration: `obj-$(CONFIG_NOVA_CORE) += nova_core.o`.
- Integration role: aggregates the Rust crate output as a single kernel object when Kconfig enables it.
- Risks: none visible here; all composition is deferred to Rust-side module layout.
- Study notes: this confirms the subtree is packaged as one kernel module rather than multiple submodules.
