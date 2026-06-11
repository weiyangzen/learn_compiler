# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37d.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37d.h`
- Purpose: broad display control header for notifier ABI, update/interlock orchestration, SOR ownership, window capability bounds, and modern head controls including cursor/LUT/CRC/dither/procamp/timings.
- Important symbols: `NV_DISP_NOTIFIER` defines completion/timestamp memory layout; `NVC37D_UPDATE`, notifier control, and interlock/window interlock flags manage synchronization with cursor/core/window channels; `NVC37D_WINDOW_SET_*_USAGE_BOUNDS` expose per-window format and scaling capabilities; `NVC37D_HEAD_SET_*` covers procamp, output resource, clocking, dither, cursor DMA and composition, output LUT control, and CRC capture.
- Dependencies/configuration: this header assumes a wider display engine than `907d`, with up to 8 heads/SORs and 32 windows visible in the constants. External code must map these indices correctly and populate notifier DMA objects.
- Integration role: likely a core display-engine class for a later architecture, with explicit capability/usage-bound reporting and stronger interlock semantics across multiple subchannels.
- Risks/study notes: this file mixes capability reporting and programming methods. There are several places where enum values changed from older headers, especially cursor format encoding, pixel-depth numbering, and CRC target selection. Treat this as generation-specific, not a drop-in replacement for `907d`.
