# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.c`
- Purpose: detects and configures attached Techwell video/audio chips (`tw2815`, `tw2864`, `tw2865`) plus the SAA712x video encoder.
- Important symbols/config:
  - Large `*_template[]` tables hold NTSC/PAL register presets for each chip family.
  - `tw_readbyte()` / `tw_writebyte()` abstract the address-map difference between TW2815 and TW286x.
  - `tw2865_setup()`, `tw2864_setup()`, and `tw2815_setup()` patch templates for PAL/NTSC, channel count, IRQ/ALINK mode, and audio topology.
  - `saa712x_setup()` writes a fixed block of encoder registers for PAL or NTSC output.
  - Control helpers expose `V4L2_CID_*` brightness/contrast/hue/saturation/sharpness plus audio gain and video-status queries.
- Dependencies/integration:
  - Uses SOLO I2C adapters exclusively.
  - Feeds V4L2 control handling and ALSA mixer handling.
  - `solo_tw28_init()` is called during device initialization and video-standard changes.
- Risks:
  - Configuration is dominated by magic register tables; correctness is table-driven, not self-describing.
  - `tw_write_and_verify()` retries blindly and suppresses permanent write errors.
  - Detection logic depends on specific ID-register values.
- Study notes:
  - Chip mix is supported: the driver tracks bitmasks `tw2865`, `tw2864`, `tw2815` per 4-channel chip slot.
  - TW286x hue/brightness are treated as signed values offset by 128, unlike TW2815.
