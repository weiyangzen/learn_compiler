# Research: sources/bpf-next/drivers/video/backlight/tdo24m.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/tdo24m.c`
Purpose: SPI LCD driver for Toppoly TDO24M/TDO35S panels using hardcoded command tables for reset, power, VGA/QVGA pass-through, and timing transfer modes. It exposes an `lcd_device` and supports power and mode switching through panel-specific serialized command writes.

Important symbols/config: `CMD0/CMD1/CMD2`, the various `lcd_*` command arrays, `tdo24m_writes()`, `tdo24m_adj_mode()`, `tdo35s_adj_mode()`, and `tdo24m_power()`. Probe chooses the panel model from `struct tdo24m_platform_data` or defaults to `TDO24M`, then sets SPI mode 3, allocates a 4-byte transmit buffer, and registers the LCD class device.

Dependencies/integration role: depends on SPI, the LCD class, and the `spi/tdo24m.h` model enum. It powers the panel on in probe and powers it off on suspend/remove/shutdown.

Risks/study notes: several higher-level callers ignore `tdo24m_writes()` return codes, so failures in the middle of a mode or power sequence can be lost. The resolution-to-mode heuristic in `tdo24m_set_mode()` treats either `xres == 640` or `xres == 480` as VGA, which is simple but loose. This file is almost entirely a command-sequence definition layer.
