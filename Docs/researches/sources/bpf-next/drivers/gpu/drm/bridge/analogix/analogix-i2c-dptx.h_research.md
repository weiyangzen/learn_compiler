# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.h

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.h`
- Purpose: register map and bitfield definitions for the ANX TX_P0 DisplayPort transmitter page.
- Important symbols/configuration: HDCP control/status, DP system/video/audio control, AUX channel registers, link training registers, downspread/scrambling, packet-send control, and buffer/AUX address fields.
- Dependencies: consumed by both the ANX78xx bridge driver and the shared AUX transfer helper.
- Integration role: this is the core symbolic interface for DP-side programming on the I2C-register-based Analogix parts.
- Risks: many fields are protocol-sensitive; incorrect use can break HDCP, AUX, or training state machines without compile-time clues.
- Study notes: pay attention to the AUX control/address macros and the link-training control block around `0xa0`-`0xe9`, since those drive most runtime behavior.
