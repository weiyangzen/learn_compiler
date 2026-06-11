# Research: sources/bpf-next/drivers/char/agp/efficeon-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/efficeon-agp.c`
- Purpose: AGP driver for Transmeta Efficeon TM8000-series integrated northbridge.
- Important symbols: Efficeon-specific `ATTPAGE` programming, `efficeon_private.l1_table`, aperture-size table, fetch/configure/cleanup/TLB flush, custom GATT create/free and insert/remove routines, PCI probe/remove/resume.
- Dependencies: PCI config access, CPU `clflush` granularity from CPUID, Intel-like AGP control registers from `intel-agp.h`, AGP backend helpers.
- Integration role: implements an Efficeon-specific two-level GATT layout where first-level entries are programmed through a special config register rather than a normal contiguous table.
- Risks: comments explicitly note unload/S3 testing gaps; code uses extensive debug `printk`s; GATT updates require explicit `clflush`, making correctness dependent on cache management.
- Study notes: this is a good example of a chipset driver that reuses AGP control-plane helpers but completely customizes GATT-table population.
