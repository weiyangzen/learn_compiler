# Research: sources/bpf-next/drivers/video/hdmi.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/hdmi.c`
- Purpose: generic HDMI infoframe library implementing init/check/pack/unpack/log helpers for AVI, SPD, Audio, Vendor, and DRM infoframes, plus DP-specific Audio packing.
- Important symbols/config: common checksum helpers; per-type `*_init`, `*_check`, `*_pack_only`, `*_pack`; dispatchers `hdmi_infoframe_pack[_only]()` and `hdmi_infoframe_unpack()`; many enum-to-string log helpers.
- Dependencies: public HDMI/DP UAPI-like structs from `<linux/hdmi.h>` and `<drm/display/drm_dp.h>`, device logging, exported symbols for reuse by display drivers.
- Integration role: central serialization/deserialization layer between structured kernel HDMI metadata and hardware/controller packet buffers.
- Risks: validation is intentionally minimal for some types (for example DRM pack-only does not re-check header fields on its own); unpackers are strict about exact versions/lengths/checksums; vendor handling only accepts HDMI IEEE OUI, rejecting other vendor infoframes.
- Study notes: `*_pack_only()` assumes caller already validated or initialized `length`; `hdmi_audio_infoframe_pack_for_dp()` reuses HDMI payload rules but emits a DP SDP header; logging helpers are useful for debugging parsed metadata.
