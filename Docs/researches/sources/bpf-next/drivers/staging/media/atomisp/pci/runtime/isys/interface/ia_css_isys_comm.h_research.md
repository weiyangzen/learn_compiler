# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys_comm.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys_comm.h`
- Common communication/types header for host-visible virtual input system handles and stream IDs.
- Important content: `SH_CSS_MAX_ISYS_CHANNEL_NODES`, typedefs for `ia_css_isys_stream_h` / `ia_css_isys_stream_cfg_t`, and `ia_css_isys_generate_stream_id(sp_thread_id, stream_id)`.
- Study note: stream IDs are a flat encoding of SP thread plus per-thread stream slot, which explains later bitset indexing in CSI RX registration code.
