# Research: sources/bpf-next/drivers/hsi/clients/Makefile

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/clients/Makefile`
Purpose: build rules for HSI client drivers.

Important symbols/configuration: maps `CONFIG_NOKIA_MODEM`, `CONFIG_SSI_PROTOCOL`, `CONFIG_CMT_SPEECH`, and `CONFIG_HSI_CHAR` to `nokia-modem.o`, `ssi_protocol.o`, `cmt_speech.o`, and `hsi_char.o`.

Dependencies: corresponding Kconfig symbols.

Integration role: straightforward object selection layer connecting client Kconfig entries to compilation.

Risks: none beyond keeping symbol/object names aligned.

Study notes: confirms which source files correspond to each user-visible HSI client option.
