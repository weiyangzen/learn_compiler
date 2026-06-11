# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.h`
Purpose: GPIO subsystem interface.

Important symbols/configuration:
- Declares GPIO init plus IR/tuner reset helpers.

Dependencies/integration:
- Used by probe and I2C/tuner setup code.

Risks:
- Minimal; notable because `ivtv_reset_tuner_gpio` is passed as a tuner callback for XC2028.

Study notes:
- Small header, but the callback signature matters for tuner driver integration.
