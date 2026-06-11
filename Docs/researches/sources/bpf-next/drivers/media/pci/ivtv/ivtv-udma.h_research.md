# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.h`
- Purpose: UDMA declarations and SG-array sync helpers.
- Important symbols: all UDMA entry points plus `ivtv_udma_sync_for_device/cpu`.
- Dependencies: `itv->udma` layout and DMA API.
- Integration role: shared contract used by YUV and framebuffer code.
- Risks: sync helpers assume `SG_handle` is valid and mapped.
- Study notes: useful for locating all host-to-decoder DMA call sites.
