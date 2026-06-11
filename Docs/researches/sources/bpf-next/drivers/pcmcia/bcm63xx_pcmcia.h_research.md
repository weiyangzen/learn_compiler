# Research: sources/bpf-next/drivers/pcmcia/bcm63xx_pcmcia.h

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/bcm63xx_pcmcia.h`
Purpose: local data definitions for the BCM63xx socket driver. Important symbols: poll interval `BCM63XX_PCMCIA_POLL_RATE`, card-type/voltage bitmask enum (`CARD_CARDBUS`, `CARD_PCCARD`, `CARD_5V`, `CARD_3V`, `CARD_XV`, `CARD_YV`), and `struct bcm63xx_pcmcia_socket` embedding `struct pcmcia_socket`, platform data, spinlock, resources, timer, status cache, and mapped bases. Dependencies: `pcmcia/ss.h`, timer APIs, Broadcom platform-data type `struct bcm63xx_pcmcia_platform_data`. Integration role: shared private contract between `bcm63xx_pcmcia.c` and platform headers; no standalone logic. Risks/study notes: `io_res` exists in the struct but is not used in the visible C file, which may indicate legacy or future expansion.
