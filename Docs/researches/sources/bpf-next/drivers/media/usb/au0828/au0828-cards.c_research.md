# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-cards.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-cards.c`
- Purpose: board database and board-specific setup for AU0828 devices.
- Important symbols: `au0828_boards[]` describes tuner type/address, analog inputs, IR presence, and I2C clocking; `au0828_usb_id_table[]` maps USB IDs to board numbers; `au0828_gpio_setup()` encodes per-board reset/power GPIO sequencing; `au0828_card_setup()` does EEPROM-based refinement.
- Dependencies/integration: used by probe in `au0828-core.c` and by analog/digital attach paths. References external subdevices `au8522`, tuner driver, and Hauppauge EEPROM parsing.
- Risks: board behavior is heavily table-driven; wrong `driver_info` or GPIO sequence breaks bring-up. `hvr950q_cs5340_audio()` shows shared-bus reset coupling between audio ADC and demod, so analog/digital transitions can be board-sensitive.
- Study notes: `hauppauge_eeprom()` mutates `dev->board.tuner_type` from EEPROM data, meaning table defaults are not always final.
