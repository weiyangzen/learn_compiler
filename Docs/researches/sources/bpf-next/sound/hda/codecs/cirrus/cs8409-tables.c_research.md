# Research: sources/bpf-next/sound/hda/codecs/cirrus/cs8409-tables.c

Source group: `group-004219-cffbf640362b`
Grouped report: `Docs/researches/groups/group-004219-cffbf640362b_research.md`

## `sources/bpf-next/sound/hda/codecs/cirrus/cs8409-tables.c`
Purpose: data-heavy companion file for the CS8409 bridge driver. It holds mixer templates, fixed-rate PCM descriptors, vendor-verb sequences, pin tables, I2C register init tables for sub-codecs, board quirk tables, and fixup tables.

Important symbols/configuration:
- Exports mixers: `cs42l42_dac_volume_mixer`, `cs42l42_adc_volume_mixer`.
- Exports fixed 48 kHz PCM descriptors: `cs42l42_48k_pcm_analog_playback/capture`.
- Board setup blobs:
  - `cs8409_cs42l42_init_verbs`, `cs8409_cs42l42_hw_cfg`, `cs8409_cs42l42_bullseye_atn`
  - `dolphin_init_verbs`, `dolphin_hw_cfg`
  - `cs8409_cdb35l56_four_init_verbs`, `cs8409_cdb35l56_four_hw_cfg`
- Sub-codec instances:
  - `cs8409_cs42l42_codec`
  - `dolphin_cs42l42_0`
  - `dolphin_cs42l42_1`
- Massive PCI quirk table `cs8409_fixup_tbl` and fixup dispatch table `cs8409_fixups`.

Dependencies/integration:
- Consumed directly by `cs8409.c` through `cs8409.h`.
- Uses `struct cs8409_i2c_param`, `struct cs8409_cir_param`, `struct sub_codec`, and HDA fixup types from the header.
- Fixup function pointers reference code defined in `cs8409.c`.

Risks:
- Hardware programming is encoded as long magic-number sequences with minimal abstraction.
- Static `struct sub_codec` instances are shared global objects; correctness depends on per-probe fields being rewritten safely.
- Quirk-table growth can make maintenance and board regression review difficult.

Study notes:
- Treat this file as declarative hardware configuration, not control flow.
- The best way to study it is per platform family: Bullseye/Warlock/Cyborg, Dolphin, then CDB35L56.
