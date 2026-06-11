# Research: sources/bpf-next/drivers/gpu/nova-core/nova_core.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/nova_core.rs`
Crate root and module entry for the Nova Core GPU driver. It wires submodules, registers the PCI adapter in `NovaCoreModule::init`, creates a global debugfs root, and relies on `DebugfsRootGuard` plus field drop order to clear that global on teardown.

Important symbols are `DEBUGFS_ROOT`, `NovaCoreModule`, `module!`, and `kernel::module_firmware!`. The main visible risk is the `static mut` global debugfs state: safety depends on the stated init/drop ordering and on no conflicting concurrent access outside those assumptions.
