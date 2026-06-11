# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.h

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.h`
- Purpose: register/bit definitions for ANX78xx RX_P0/RX_P1 and TX_P1 pages.
- Important symbols/configuration: HDMI mute/status bits, TMDS control, audio exception/mode bits, packet/infoframe offsets, HDCP shadow/status fields, DP TX link-training registers, and audio interface registers.
- Dependencies: includes `analogix-i2c-dptx.h` and `analogix-i2c-txcommon.h`, so this header is one layer in the full per-page register map.
- Integration role: gives the C driver symbolic access to otherwise raw page/register constants for receiver setup, AVI/audio packet handling, and training-data tuning.
- Risks: register comments reflect vendor naming and some undocumented fields; correctness depends on page selection being right because many offsets are small and reused across pages.
- Study notes: the file is mostly RX-side definitions plus TX_P1 tuning/audio registers; TX_P0/TX_P2 live in the sibling headers.
