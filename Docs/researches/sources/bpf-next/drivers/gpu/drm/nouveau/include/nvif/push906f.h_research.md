# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push906f.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push906f.h`
Packet-format wrapper for NV906F DMA streams with subchannels and multiple secondary ops. It defines `PUSH_HDR()` plus `PUSH_MTHD_HDR`, `PUSH_NINC_HDR`, `PUSH_IMMD_HDR`, and `PUSH_1INC_HDR`, exposing incrementing, non-incrementing, immediate, and one-increment encodings. Depends on `push.h` and `cl906f.h`; integration role is enabling the generic macro layer to target newer DMA command formats. Risk is higher because wrong `SEC_OP` or count values change packet meaning entirely.
