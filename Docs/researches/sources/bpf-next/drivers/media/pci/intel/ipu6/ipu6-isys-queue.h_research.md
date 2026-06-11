# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.h`
- Purpose: queue-side data model for ISYS capture buffers and per-video queue state.
- Key symbols/config: `struct ipu6_isys_queue` holds vb2 queue plus `active`/`incoming` lists and `fw_output`; `struct ipu6_isys_video_buffer` extends `vb2_v4l2_buffer` with `ipu6_isys_buffer` and cached `dma_addr`; helper container macros translate between vb2, queue, and driver-private wrappers.
- Dependencies/integration/risks: exported helpers are used by video and firmware-response paths; `str2mmio_flag` is the per-buffer error latch used when firmware reports stream-to-MMIO issues; correctness depends on callers moving list nodes only under the queue spinlock.
