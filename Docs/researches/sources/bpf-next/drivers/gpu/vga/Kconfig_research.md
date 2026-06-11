# Research: sources/bpf-next/drivers/gpu/vga/Kconfig

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/vga/Kconfig`
Defines `CONFIG_VGA_SWITCHEROO` for laptop hybrid-graphics switching support. It is tightly platform-gated (`X86`, `ACPI`, `PCI`, framebuffer console constraints) and selects `VGA_ARB`.

Its integration role is enabling the `vga_switcheroo` subsystem for muxed hybrid laptops. The study note is that the help text is user-facing and explicitly centered on older hybrid-graphics laptop designs.
