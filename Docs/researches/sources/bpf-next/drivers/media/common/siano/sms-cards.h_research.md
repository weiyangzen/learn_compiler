# Research: sources/bpf-next/drivers/media/common/siano/sms-cards.h

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/siano/sms-cards.h`
- Purpose: public board-definition header for the Siano common layer.
- Important symbols: board ID constants, `struct sms_board_gpio_cfg`, `struct sms_board`, board-event enum, LED state constants, and prototypes for board policy helpers.
- Dependencies: `smscoreapi.h`, USB headers, and `smsir.h`.
- Integration role: shared type contract between `sms-cards.c` and the rest of the Siano stack; board structs bundle both static metadata and GPIO wiring.
- Risks: many fields are plain `int`/`char *` without const qualification, so callers could mutate board definitions accidentally; the board ID space is manual and must match the table order in `sms-cards.c`.
- Study notes: this header is the schema for the board database; reading it first makes the large initializer table in `sms-cards.c` easier to parse.
