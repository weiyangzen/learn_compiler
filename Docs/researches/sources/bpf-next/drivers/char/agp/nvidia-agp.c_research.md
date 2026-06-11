# Research: sources/bpf-next/drivers/char/agp/nvidia-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/nvidia-agp.c`
- Purpose: NVIDIA nForce/nForce2 AGPGART host-bridge driver with custom aperture/GART layout and TLB flush behavior.
- Important symbols: `nvidia_private` secondary-device bundle; `nvidia_init_iorr()` for AMD K7 IORR setup; `nvidia_configure()`, `nvidia_insert_memory()`, `nvidia_remove_memory()`, `nvidia_tlbflush()`; driver table `nvidia_driver`; PCI probe/remove hooks.
- Dependencies: generic AGP core for most memory ops, PCI secondary function discovery, x86 MSR access for IORR, and chipset-specific aperture probing.
- Integration role: wraps NVIDIA chipset register programming around generic GATT allocation and page management, but overrides insert/remove because apertures smaller than 64M still use a full 64k directory with an offset window.
- Risks: architecture-specific `rdmsr/wrmsr` path ties it tightly to AMD K7-era behavior; probe fails if companion devices are missing; aperture MMIO mapping is fixed to `33 * PAGE_SIZE`; global private state again limits multiple bridges.
- Study notes: the key deviation from generic code is `pg_offset` and `num_active_entries`, which compensate for NVIDIA’s partial-aperture-with-full-directory hardware model.
