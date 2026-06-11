# Research: sources/bpf-next/drivers/vfio/pci/pds/dirty.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/dirty.c`
Purpose: implements VFIO DMA logging for PDS devices by configuring device-side dirty regions, caching seq/ack bitmaps, and translating them into `iova_bitmap` updates. Important symbols: region/bitmap/SGL allocators, `pds_vfio_dirty_enable/disable`, seq/ack transfer path, bitmap XOR processing, and VFIO log op entry points. Dependencies/integration: uses interval trees from VFIO dirty-range setup, DMA-mapped region-info/bitmap buffers, PDS dirty adminq commands from `cmds.c`, and `state_mutex` from the device layer. Risks/study notes: region math and bitmap sizing/alignment are delicate; code assumes queried IOVA spans a single tracked region; bitmap ownership spans vmalloc, DMA-mapped SGL metadata, and host/device seq-ack synchronization.
