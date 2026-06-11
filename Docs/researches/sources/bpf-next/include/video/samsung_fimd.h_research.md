# Research: sources/bpf-next/include/video/samsung_fimd.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/samsung_fimd.h`
Pure register/bitfield header for Samsung FIMD display controllers, covering global timing (`VIDCON*`, `VIDTCON*`), per-window format/composition (`WINCON`, `VIDOSD`, `VIDW_BUF_*`), interrupts, color keying, dithering, palettes, and blending. It integrates into SoC display drivers as the authoritative programming vocabulary; risks are SoC-version differences (plain vs v8 offsets, `SHADOWCON`, window-specific BPP constraints) and many `_E()`/mask macros that must be paired correctly for 11/13-bit coordinate fields.
