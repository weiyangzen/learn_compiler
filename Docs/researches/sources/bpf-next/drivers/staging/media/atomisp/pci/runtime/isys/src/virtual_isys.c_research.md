# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.c`
- High-level constructor/configurator for 2401 “virtual input system” streams: it allocates per-stream resources, derives frontend/backend/stream2mmio/ibuf/DMA configs, and releases them on teardown.
- Important routines: `ia_css_isys_stream_create/destroy/calculate_cfg`, resource acquisition helpers (`acquire_sid`, `acquire_ib_buffer`, `acquire_dma_channel`, `acquire_be_lut_entry`), and calculators such as `calculate_stride`, `calculate_be_cfg`, `calculate_ibuf_ctrl_cfg`, `calculate_isys2401_dma_port_cfg`.
- Risks/study notes: this file is the integration center for all ISYS resource managers and many firmware-facing config structs. Correctness depends on matching hidden hardware expectations around stride/alignment, packet-type classification, online buffering, and metadata duplication; failures partially unwind resources manually.
