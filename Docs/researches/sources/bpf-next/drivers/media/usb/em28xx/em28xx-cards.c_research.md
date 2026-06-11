# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-cards.c

Source group: `group-002253-27b214ffbde3`
Grouped report: `Docs/researches/groups/group-002253-27b214ffbde3_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-cards.c`
- Purpose: board database and probe/orchestration layer for em28xx USB devices. It maps USB IDs and heuristics to board models, GPIO reset scripts, input topology, tuner/audio/IR metadata, transport capabilities, and module loading behavior.
- Important symbols/configuration:
  - Module params: `tuner`, `disable_ir`, `disable_usb_speed_check`, `card[]`, `usb_xfer_mode`.
  - `em28xx_boards[]` is the central hardware description table. Entries encode decoder type, tuner type, GPIO sequences, inputs, audio muxing, IR maps, DVB presence, bus defaults, LEDs/buttons, and special flags like `has_dual_ts`, `is_webcam`, `is_em2800`.
  - `em28xx_id_table[]` maps USB VID:PID to model enums; unknown/generic IDs initially land on placeholder board types.
  - `em28xx_eeprom_hash[]` and `em28xx_i2c_hash[]` support heuristic board identification for generic USB IDs.
- Key control flow:
  - `em28xx_usb_probe()` enumerates endpoints/altsettings via `em28xx_check_usb_descriptor()`, infers presence of vendor audio, analog video, and DVB, enforces high-speed USB unless overridden, initializes `struct em28xx`, selects bulk/isoc transfer preference, and schedules submodule loading.
  - `em28xx_init_dev()` reads chip ID, sets low-level characteristics (`wait_after_write`, `eeprom_addrwidth_16bit`, bus setup), initializes media/I2C, runs `em28xx_pre_card_setup()`, then finalizes board-specific setup with `em28xx_card_setup()`.
  - `em28xx_card_setup()` handles webcam sensor probing, late board hinting, Hauppauge EEPROM parsing, tuner override, warning on non-validated boards, and dynamic construction of `dev->amux_map`.
  - `request_module_async()` is the integration hinge that loads `em28xx-v4l`, `em28xx-alsa`, `em28xx-dvb`, `em28xx-rc`, or `snd-usb-audio` depending on discovered capabilities.
- Dependencies/integration:
  - Strongly coupled to `em28xx-core.c` for register access, GPIO application, mode switching, extension lifecycle, and device freeing.
  - Depends on many media subsystem components: tuner drivers, decoders (`saa7115`, `tvp5150`, `tvaudio`, `msp3400`), EEPROM parsing, RC maps, and Media Controller support.
  - Dual-tuner devices use `em28xx_duplicate_dev()` to clone a secondary logical device sharing the same physical USB interface.
- Risks:
  - Hardware knowledge is data-driven and brittle: many reset scripts are magic register/delay sequences with comments indicating uncertainty or partial validation.
  - Heuristic identification (`em28xx_hint_board`) is explicitly “not 100% failproof”; wrong hints can misconfigure GPIOs, tuner type, or input routing.
  - Endpoint classification in `em28xx_check_usb_descriptor()` relies on observed conventions for addresses `0x82`-`0x8a`; unusual firmware layouts may be misdetected.
  - `em28xx_duplicate_dev()` uses `kmemdup()` on the whole device object; correctness depends on later reinitialization of shared/owned fields and careful teardown.
- Study notes: read this file as a declarative hardware map plus probe state machine. The most important pieces are `em28xx_boards[]`, `em28xx_usb_probe()`, `em28xx_card_setup()`, and the async module-request path.
