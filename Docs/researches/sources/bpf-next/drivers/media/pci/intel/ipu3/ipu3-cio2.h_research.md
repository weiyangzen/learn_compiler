# Research: sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.h`
- Purpose: shared ABI/header for the IPU3 CIO2 driver, defining device/queue/buffer structs, FBPT entry layout, register offsets/bitfields, limits, and small helpers.
- Important symbols: `struct cio2_device`, `struct cio2_queue`, `struct cio2_buffer`; `struct cio2_fbpt_entry` is packed and mirrors the DMA-consumed table format; constants like `CIO2_MAX_LOPS`, `CIO2_MAX_BUFFERS`, `CIO2_NUM_PORTS`, `CIO2_DMA_CHAN`, and extensive `CIO2_REG_*`/bit macros define the hardware contract.
- Dependencies: kernel DMA/PAGE primitives and V4L2/media/vb2 types; the header assumes external definitions for PCI, async notifier, and media graph helpers.
- Integration role: centralizes the memory/register ABI used by `ipu3-cio2.c`; any mismatch here changes DMA programming, interrupt decoding, or media-entity topology.
- Risks: packed unioned FBPT structure is layout-sensitive; register macros encode non-obvious interrupt/DMA bit mappings; queue sizing (`PAGE_SIZE / 16 / CIO2_MAX_LOPS`) quietly constrains ring depth.
- Study notes: read this before the `.c` file; the interrupt bit macros and FBPT layout explain most of the low-level code paths.
