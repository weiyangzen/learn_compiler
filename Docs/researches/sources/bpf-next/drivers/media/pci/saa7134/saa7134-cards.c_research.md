# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-cards.c

Source group: `group-002171-cd366ac12f32`
Grouped report: `Docs/researches/groups/group-002171-cd366ac12f32_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-cards.c`

Purpose: board database and board-specific bring-up logic for the saa7134 family. The file is both a large declarative registry of supported cards and the imperative glue that maps PCI IDs, EEPROM data, GPIO sequences, tuner callbacks, and hybrid analog/digital mode switching into a concrete `saa7134_dev` configuration.

Important symbols/configuration:
- `saa7134_input_name[]`: string names for logical input enums.
- `saa7134_boards[]`: central per-board table. Entries define `.name`, `.audio_clock`, tuner/radio types and I2C addresses, input routing (`.type/.vmux/.amux/.gpio`), optional `.radio`/`.mute`, GPIO masks, MPEG mode, TS mode, video-port options, and tuner helper config (`.tda9887_conf`, `.tda829x_conf`, `.rds_addr`, etc.).
- `saa7134_bcount`: board-table size.
- `saa7134_pci_tbl[]`: PCI subsystem-ID mapping from hardware IDs to `driver_data = SAA7134_BOARD_*`.
- Tuner callback helpers:
  - `saa7134_xc2028_callback`
  - `saa7134_xc5000_callback`
  - `saa7134_tda8290_callback` plus AGC helpers for `tda18271`
  - exported `saa7134_tuner_callback`
- Board init stages:
  - `saa7134_board_init1()`: pre-I2C GPIO/power/remote setup.
  - `saa7134_board_init2()`: I2C-dependent board fixups, hybrid-mode initialization, tuner instantiation, and tuner-specific setup.
- `saa7134_tuner_setup()`: builds `tuner_setup`/`v4l2_priv_tun_config` payloads and pushes them to tuner subdevices.

Dependencies/integration:
- Pulls in multiple tuner/demod headers: `xc2028.h`, `tea5767.h`, `tda18271.h`, `xc5000.h`, `s5h1411.h`, plus `v4l2-common` and `tveeprom`.
- Uses V4L2 subdevice plumbing (`v4l2_i2c_new_subdev`, `saa_call_all`) and raw I2C transactions (`i2c_transfer`, `i2c_master_recv`) to discover or configure board peripherals.
- Board-table fields are consumed later by the rest of the saa7134 stack for input routing, tuner selection, remote-control handling, MPEG/DVB mode, and audio path selection. In particular, `.amux` values feed the ALSA file’s source selection logic.

Behavior notes:
- `board_init1()` is mostly GPIO choreography: powering tuners up/down, selecting analog vs digital mode, resetting chips, and assigning `dev->has_remote` (`GPIO` vs `I2C` remote handling).
- `board_init2()` performs board-specific EEPROM/I2C inspection and can rewrite `dev->board`/`dev->tuner_type` at runtime for ambiguous subsystem IDs or hybrid variants.
- Hybrid boards frequently receive an explicit “initialize analog mode” I2C write before tuner probing.
- `hauppauge_eeprom()` decodes Hauppauge analog EEPROM data and warns on unknown models.
- `saa7134_tuner_callback()` dispatches by `dev->tuner_type`, not by the incoming `component` value.

Risks/study notes:
- This file is highly data-driven; any bad board-table entry directly affects muxing, GPIO polarity, tuner probing, audio routing, or remote control behavior.
- Many entries/comments are explicitly marked untested, “FIXME”, or workarounds, so confidence varies by board.
- There is at least one visible PCI-ID conflict: `subvendor 0x185b`, `subdevice 0xc100` appears twice in `saa7134_pci_tbl`, first mapping to `SAA7134_BOARD_VIDEOMATE_TV` and later to `SAA7134_BOARD_VIDEOMATE_TV_GOLD_PLUS`; table order means the later one is effectively shadowed.
- Several init paths use magic EEPROM offsets (`eedata[0x41]`, `eedata[0x49]`, etc.) and magic I2C payloads with minimal error handling, so regressions are easy to introduce if board definitions change.
- Some tuner reset/AGC helpers toggle GPIOs with board-specific sleeps; timing assumptions are embedded in code rather than described declaratively.
- For studying the wider subsystem, this file is the best map of which boards are analog-only, hybrid, or DVB-oriented, and which input `.amux` values are expected to line up with the ALSA capture-source code.
