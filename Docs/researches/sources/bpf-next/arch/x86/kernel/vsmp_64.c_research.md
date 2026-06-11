# Research: sources/bpf-next/arch/x86/kernel/vsmp_64.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/vsmp_64.c`
Purpose: detects ScaleMP vSMP systems, programs their control registers, and optionally caps CPU count when native vSMP kernel support is absent.

- Important symbols: `detect_vsmp_box()`, `set_vsmp_ctl()`, `vsmp_cap_cpus()`, `vsmp_init()`, global `is_vsmp`.
- Dependencies: early PCI config reads, early ioremap, ScaleMP vendor/device IDs, `setup_max_cpus`, optional `/proc` IRQ affinity disabling, and `CONFIG_PCI` / `CONFIG_SMP` / `CONFIG_X86_VSMP`.
- Integration role: early platform quirk hook that modifies interrupt-routing policy and CPU bring-up limits on ScaleMP hardware.
- Risks: hardware-specific MMIO assumptions; misdetection or wrong topology decoding would either do nothing or artificially cap CPUs / alter interrupt handling.
- Study notes: the code is intentionally narrow; the main behavior split is between “supported vSMP kernel” and “generic kernel on vSMP hardware”.
