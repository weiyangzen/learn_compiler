# Research: sources/bpf-next/drivers/nfc/st95hf/Makefile

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st95hf/Makefile`
Purpose: Build rule for the ST95HF driver.

Important symbols/configuration: module `st95hf.o` is composed of `spi.o` and `core.o`.

Dependencies/integration: confirms a split between SPI transport and shared driver core.

Risks/study notes: with only build metadata visible, study of behavior must come from unseen `spi.c`/`core.c`; no further inference is justified.
