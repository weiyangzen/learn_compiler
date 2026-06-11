# Research: sources/bpf-next/drivers/net/wan/slic_ds26522.h

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/slic_ds26522.h`
- Purpose: register map and bit definitions for the DS26522 framer/LIU.
- Important symbols/config: address ranges for receive/transmit framer, LIU, BERT, and global regs; mode bits for T1/E1 selection, clocks, resets, impedance, and loopback; small enums for line rate, transfer mode, and supported card type.
- Dependencies: included only by `slic_ds26522.c` in the visible subset.
- Integration role: ABI for register programming in the SPI driver; constants define the exact hardware sequencing used during init.
- Risks/study notes: the header contains both general chip definitions and some platform-ish values (`MAX_NUM_OF_CHANNELS`, board revisions). The file path comment mentions `drivers/tdm/line_ctrl`, which suggests it may have been moved or copied.
