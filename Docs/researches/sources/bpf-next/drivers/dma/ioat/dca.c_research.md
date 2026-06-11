# Research: sources/bpf-next/drivers/dma/ioat/dca.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/ioat/dca.c`
Purpose: DCA provider support for Intel IOAT DMA, including BIOS capability checks, requester slot management, and APIC-ID-to-DCA-tag mapping.

Important symbols/configuration:
- BIOS/CPU gating: `system_has_dca_enabled()`, `dca_enabled_in_bios()`.
- Provider-private state: `struct ioat_dca_priv` with MMIO bases, requester slots, and `tag_map`.
- DCA ops implementation: `ioat_dca_add_requester()`, `ioat_dca_remove_requester()`, `ioat_dca_get_tag()`, `ioat_dca_dev_managed()`.
- Initialization: `ioat_dca_init()` discovers DCA register block, counts requester slots, enables prefetch/MEMWR controls, validates tag map, and registers a `dca_provider`.

Dependencies:
- Linux DCA framework (`struct dca_provider`, `register_dca_provider()`).
- IOAT MMIO register definitions from local `registers.h` and device types from `dma.h`.
- x86 CPUID/APIC helpers, including a non-SMP fallback.

Integration role:
- Lets other PCIe requesters register with the IOAT DCA engine so DMA traffic can use CPU-cache-aware tags.

Risks:
- DCA is heavily platform/firmware dependent; incorrect BIOS tag programming causes hard disable with taint.
- Requester slot management assumes a fixed global requester table format and limited requester count (`slots` from hardware).
- `ioat_dca_get_tag()` ignores `dev`; tags are CPU-derived only once the requester is admitted.

Study notes:
- The key hardware abstraction is the 8-byte `tag_map`, not the requester bookkeeping.
- Initialization is conservative: no DCA unless CPU feature, BIOS enablement, DCA block presence, slot table, and valid tag map all line up.
