# Research: sources/bpf-next/drivers/media/pci/zoran/videocodec.h

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/videocodec.h`
- Purpose: declares the internal codec API, command constants, marker structs, master/slave interfaces, and helper conversions back to `struct zoran`.
- Important symbols/config: `struct videocodec` defines setup/unset, mode/video/control callbacks, optional interrupt/image hooks, and codec identity flags/types; `struct videocodec_master` supplies register read/write callbacks and capability flags; many `CODEC_S_/G_` command IDs support JPEG target size, scale, APP/COM markers, and status.
- Dependencies/integration: includes `zoran.h` at the end so `videocodec_*_to_zoran()` can reinterpret `master->data`; shared by `videocodec.c` and per-chip codec files.
- Risks: API is loose and largely convention-based; `magic` and `type` are mostly advisory; data payloads for `control()` are untyped beyond command ID/size.
- Study notes: the long comment block is useful context; the actual code paths in this subset mainly use `set_mode`, `set_video`, `control`, and the master’s register callbacks.
