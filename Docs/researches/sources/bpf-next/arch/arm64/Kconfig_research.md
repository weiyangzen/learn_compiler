# Research: sources/bpf-next/arch/arm64/Kconfig

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm64/Kconfig`
- Massive ARM64 architecture Kconfig root defining the base `ARM64` platform, selected generic capabilities, page-size/VA/PA choices, compat mode, virtualization/Xen, security hardening, errata workarounds, architectural extensions, and boot/power options.
- Important study areas visible here are: `ARCH_SUPPORTS_UPROBES`, `KERNEL_MODE_NEON`, `COMPAT` and `COMPAT_VDSO`, `XEN`, the page-size/VA/PA choice interactions, and the long errata menu that gates runtime patching behavior. The main risk is configuration coupling: many features depend on toolchain probes, page-size choices, or hidden architecture assumptions, so changing one option can alter ABI, memory layout, or mitigation coverage.
