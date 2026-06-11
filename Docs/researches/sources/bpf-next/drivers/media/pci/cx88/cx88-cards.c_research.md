# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-cards.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-cards.c`
- Purpose: board database and platform bring-up layer for the cx88 family.
- Important symbols: module params `tuner[]`, `radio[]`, `card[]`, `latency`, `disable_ir`; giant `cx88_boards[]` table of per-board GPIO/input/audio/tuner metadata; `cx88_subids[]` PCI subsystem ID map; EEPROM decoders `leadtek_eeprom`, `hauppauge_eeprom`, `gdi_eeprom`; tuner reset callbacks `cx88_tuner_callback` and board-specific helpers; bring-up functions `cx88_card_setup_pre_i2c`, `cx88_card_setup`, `cx88_setup_xc3028`; lifetime/setup `cx88_get_resources` and `cx88_core_create`.
- Dependencies: shared `cx88.h`, tuner-specific headers (`tea5767.h`, `xc4000.h`), V4L2 I2C helper registration, IR and I2C init routines, and MMIO GPIO manipulation from the shared core.
- Integration role: this file decides what hardware variant exists, how to reset and mux it, which tuners/demods to probe, and what runtime callbacks later DVB/analog code will rely on.
- Risks: the behavior is dominated by hardcoded tables and GPIO magic values; wrong autodetection or wrong `card=` override can misconfigure buses; some tuner probing is intentionally broad; several board paths depend on precise reset timing and undocumented side effects.
- Study notes: start with `cx88_core_create()`, then follow `boardnr` through `cx88_card_setup_pre_i2c()`, `cx88_i2c_init()`, and `cx88_card_setup()`. The board tables are the source of truth for most later conditionals.
