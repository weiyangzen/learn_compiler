# Research: sources/bpf-next/drivers/char/agp/amd64-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/amd64-agp.c`
- Purpose: AGP GART driver for AMD64 on-CPU northbridges plus compatible external AGP bridges (AMD 8151, NVIDIA nForce3, ULi, VIA, SiS).
- Important symbols: aperture-size tables, northbridge configure/cleanup helpers, aperture validation/fixup (`agp_aperture_valid()`, `fix_northbridge()`, `cache_nbs()`), vendor-specific init (`amd8151_init()`, `uli_agp_init()`, `nforce3_agp_init()`), probe/remove/resume, global `aperture_resource` and `agp_bridges_found`.
- Dependencies: x86 AMD NB/GART APIs, e820/aperture helpers, PCI bridge probing, shared AGP backend.
- Integration role: configures the CPU northbridge GART and then optionally mirrors aperture settings into external AGP bridges; it is the main AGP backend on AMD64 systems.
- Risks: aperture fixup logic is BIOS-workaround-heavy and partially architecture-conditional; only one AGP bridge is allowed (`Highlander principle`); unsupported bridges may be dynamically accepted when `agp_try_unsupported` is enabled.
- Study notes: this file mixes chipset driver logic with platform repair logic; `fix_northbridge()` is the key routine for understanding BIOS/aperture recovery.
