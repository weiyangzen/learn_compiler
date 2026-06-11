# Research: sources/bpf-next/drivers/media/radio/radio-gemtek.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-gemtek.c`
- Purpose: ISA driver for GemTek radio cards using a BU2614FS-like serial protocol, implemented via the `radio-isa` framework with optional auto-probing and optional “hard mute”.
- Important symbols/deps: `struct gemtek`, extensive BU2614 field macros and `gemtek_bu2614_set()`, transmission routine `gemtek_bu2614_transmit()`, frequency conversion `gemtek_convfreq()`, probe routine that validates bus response, `hardmute` module parameter.
- Integration/risk/study notes: this driver embeds a full custom PLL word builder instead of using `lm7000.h`. Risks are reverse-engineered protocol assumptions, many magic timing/bit-layout constants, and behavior changes under `hardmute` where muted state powers down the PLL.
