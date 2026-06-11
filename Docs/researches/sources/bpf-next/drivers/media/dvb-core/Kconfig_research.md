# Research: sources/bpf-next/drivers/media/dvb-core/Kconfig

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/dvb-core/Kconfig`
Purpose: DVB core configuration, including the opt-in mmap/VB2 path used by DVB demux/DVR nodes.

Important symbols/configuration:
- `CONFIG_DVB_MMAP` enables the experimental DVB mmap API and `select`s `VIDEOBUF2_VMALLOC`.
- `CONFIG_DVB_NET` controls DVB network support.
- `CONFIG_DVB_MAX_ADAPTERS`, `CONFIG_DVB_DYNAMIC_MINORS`, `CONFIG_DVB_DEMUX_SECTION_LOSS_LOG`, and `CONFIG_DVB_ULE_DEBUG` tune device count and debugging behavior.

Dependencies/integration:
- `DVB_MMAP` depends on `DVB_CORE` and on `VIDEO_DEV=y || VIDEO_DEV=DVB_CORE`, tying DVB mmap support to the media/videobuf2 stack.
- The vmalloc selector aligns with the DVB-side use of `dvb_vb2` rather than DMA-focused allocators.

Risks:
- `DVB_MMAP` is explicitly marked experimental.
- Increasing `DVB_MAX_ADAPTERS` raises baseline memory usage.

Study notes:
- This file explains why DVB-side mmap support in `dmxdev.c` is heavily `#ifdef CONFIG_DVB_MMAP`.
- The allocator choice here is configuration-driven, not dynamic.
