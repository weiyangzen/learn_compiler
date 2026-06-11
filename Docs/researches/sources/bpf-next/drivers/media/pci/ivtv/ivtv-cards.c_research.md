# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.c`
Purpose: board database plus small V4L2-facing helpers. Most of the file is static `struct ivtv_card` data describing supported CX23415/CX23416 boards: capabilities, input routing, GPIO behavior, tuner choices, PCI ID matches, and I2C probe address sets.

Important symbols/configuration:
- `ivtv_i2c_std`, `ivtv_i2c_radio`, `ivtv_i2c_tda8290`: canned tuner/demod/radio probe address lists.
- Per-board `ivtv_card_*` entries define `hw_*` bitmasks, `video_inputs`, `audio_inputs`, `radio_input`, GPIO tables, tuner fallbacks, optional `xceive_pin`, and `pci_list`.
- `ivtv_card_list[]` is the driver’s canonical card index table; variant cards with shared PCI IDs are intentionally last.
- Helpers `ivtv_get_card`, `ivtv_get_input`, `ivtv_get_output`, `ivtv_get_audio_input`, `ivtv_get_audio_output` translate card tables into V4L2 objects.

Dependencies/integration:
- Depends on `ivtv-cards.h` structs/constants, `ivtv-driver.h` for `struct ivtv`, and external media chip headers for mux/audio/video input constants.
- Used by probe-time autodetection in `ivtv-driver.c`, by GPIO/I2C registration paths, and by ioctl/file-op code exposing enumerated inputs/outputs.

Risks:
- `ivtv_get_input`/`ivtv_get_audio_input` index into static name arrays via `video_type - 1` / `audio_type - 1`; malformed table entries would misindex.
- Card behavior is table-driven; wrong GPIO masks or tuner mappings can silently break audio/video routing.
- Ordering of `ivtv_card_list[]` matters for variant detection and must stay aligned with enum-style indices in the header.

Study notes:
- Treat this as the hardware manifest layer.
- Note the split between `hw_all` desired hardware and later runtime `hw_flags` detection.
- Hauppauge cards are special: EEPROM data can override PCI-based assumptions.
