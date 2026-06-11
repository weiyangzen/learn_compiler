# Research: sources/bpf-next/drivers/parisc/lba_pci.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/lba_pci.c`
- Purpose: PA-RISC LBA/Elroy/Mercury PCI host bridge driver. It provides PCI config-space access, I/O-port accessors, resource discovery, root-bus creation, bus fixups, and a few device quirks.
- Important symbols/config:
  `elroy_cfg_ops` and `mercury_cfg_ops` implement two config-space access paths.
  `LBA_CFG_*` macros encode the fragile config-cycle workarounds for early Elroy/LBA revisions.
  `lba_fixup_bus()` claims host/bridge resources and routes IRQs via `iosapic_fixup_irq()`.
  `lba_pat_resources()` and `lba_legacy_resources()` build `struct resource` ranges from PAT firmware or legacy registers.
  `lba_driver_probe()` is the main attach path; it chooses cfg ops, initializes hardware, gathers resources, creates the PCI root bus, scans children, assigns resources on PAT systems, and finally locks down probing with `LBA_FLAG_SKIP_PROBE`.
  `lba_set_iregs()` is an exported helper used by SBA code to program IBASE/IMASK.
- Dependencies:
  Linux PCI core, parisc device/driver framework, PAT/PDC firmware calls, IOSAPIC support, and SBA/IOMMU helpers from `iommu.h` / `sba_iommu.c`.
- Integration role: this is the PA-RISC PCI host-controller side for LBA-based machines; SBA provides DMA/IOMMU, while this file handles discovery, config transactions, BAR windows, and IRQ plumbing.
- Risks:
  heavy reliance on posted-write flushes and revision-specific workarounds;
  config-cycle error handling is macro-heavy and easy to break;
  some paths intentionally ignore or truncate resource conflicts;
  bus numbering is firmware-influenced and later renumbered, so assumptions about stable bus IDs are unsafe.
- Study notes:
  focus first on `lba_driver_probe()`, `lba_hw_init()`, `lba_pat_resources()/lba_legacy_resources()`, then the two cfg-op implementations;
  note the split between legacy NPIOP access (`astro_iop_base`) and PAT PIOP-in-GMMIO access;
  the late PCI fixups at the bottom hide broken built-in devices by zeroing `dev->device`.
