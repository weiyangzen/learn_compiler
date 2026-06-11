# Research: sources/bpf-next/sound/pci/ice1712/ews.h

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/ews.h`
Purpose: TerraTec-family board IDs, human-readable descriptors, GPIO bit definitions, and fixed I2C addresses consumed by `ews.c`.

Important symbols/configuration:
- `EWS_DEVICE_DESC`: supported card names.
- `ICE1712_SUBDEVICE_*`: subsystem IDs for EWX2496, EWS88MT, EWS88D, DMX6Fire, Phase88, TS88.
- GPIO pin macros for:
  - EWX2496 sensitivity, RW, serial data/clock
  - EWS88 shared serial/RW bits and CS8414 rate bits
  - DMX6Fire AK4524 chip-select mask and GPIO transport bits
- Fixed I2C addresses/macros:
  - `ICE1712_EWS88MT_CS8404_ADDR`, `*_INPUT_ADDR`, `*_OUTPUT_ADDR`
  - `ICE1712_EWS88D_PCF_ADDR`
  - `ICE1712_6FIRE_PCF9554_ADDR`, `ICE1712_6FIRE_CS8427_ADDR`

Dependencies:
- Exports `snd_ice1712_ews_cards[]`, tying into `struct snd_ice1712_card_info`.

Integration role:
- Encodes the electrical board map that `ews.c` uses for bus bit-banging and control construction.
- Keeps model/subdevice lookup data centralized for `ice1712.c`.

Risks:
- Address macros are right-shifted 7-bit forms for some devices but not obviously for `ICE1712_6FIRE_CS8427_ADDR`; callers must know each API’s expected address format.
- Header comments imply pin/function reuse across boards, increasing chance of polarity mistakes if code is extended.

Study notes:
- Most of the complexity in `ews.c` is driven directly by this header’s per-board GPIO and address definitions.
- Distinguish expander-backed boards (`EWS88MT`, `EWS88D`, `DMX6Fire`) from plain GPIO-only EWX paths.
