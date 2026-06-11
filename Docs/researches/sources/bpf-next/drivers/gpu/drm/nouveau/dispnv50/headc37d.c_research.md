# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc37d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc37d.c`
- Purpose: Volta-era head backend with new cursor composition path, output LUT programming model, static window mapping, and simplified viewport programming.
- Important symbols/config: `headc37d_or()` remaps `asyh->or.depth` through a hacky compatibility switch; `headc37d_olut()` uses `HEAD_SET_CONTROL_OUTPUT_LUT` with 257/1025 sizing; `headc37d_mode()` directly pokes undocumented offsets via `PUSH_NVSQ` for interlace/blank2 and sets head usage bounds inline; `headc37d_static_wndw_map()` assigns two windows per head. Risk/study note: several `XXX` comments and raw offsets indicate incomplete documentation and likely fragile hardware knowledge.
