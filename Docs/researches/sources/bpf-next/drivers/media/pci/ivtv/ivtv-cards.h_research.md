# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.h`
Purpose: shared card-model ABI for the ivtv driver. It defines supported card IDs, hardware feature bits, routing constants, GPIO descriptor structs, tuner/I2C metadata, and the main `struct ivtv_card`.

Important symbols/configuration:
- Card indices `IVTV_CARD_*` and `IVTV_CARD_LAST`; variant cards are defined after the base range.
- `enum ivtv_hw_bits` plus `IVTV_HW_*` bitmasks encode subdevices and IR blocks.
- Input constants like `IVTV_CARD_INPUT_VID_TUNER`, `IVTV_SAA71XX_*`, `IVTV_SAA717X_*`.
- `struct ivtv_card` aggregates board description: capabilities, chip inventory, inputs, outputs, GPIO behavior, tuner fallbacks, I2C probe sets, and PCI match table.

Dependencies/integration:
- Included by almost every ivtv source file.
- Its bit definitions drive I2C subdevice registration, GPIO subdevice behavior, capability exposure, and probe-time routing decisions.

Risks:
- Header comments explicitly warn that variant cards must stay last; index drift would desynchronize module parameter `cardtype`, `ivtv_card_list[]`, and autodetect logic.
- `name`/`comment` are mutable `char *` fields even though assigned string literals; code treats them as read-only.

Study notes:
- This header is the core schema for board support.
- The GPIO sub-structs are effectively declarative register programming tables consumed by `ivtv-gpio.c`.
