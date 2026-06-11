# Research: sources/bpf-next/sound/sh/aica.h

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/sh/aica.h`
Purpose: shared hardware definitions and driver-private structs for the AICA driver.

- Important symbols: fixed physical addresses (`G2_FIFO`, `SPU_MEMORY_BASE`, `ARM_RESET_REGISTER`), buffer sizing constants, DMA/channel constants, command enums (`AICA_CMD_*`), format enums (`SM_*`), `struct aica_channel`, and `struct snd_card_aica`.
- Integration role: `aica.c` uses this header as the register/ABI contract for SPU memory layout and control block format written into device RAM.
- ABI relevance: `struct aica_channel` layout is effectively hardware-facing because `spu_memload()` copies it into SPU control memory.
- Risks: all addresses and sizes are hard-coded and platform-specific; any struct layout drift would break firmware/hardware communication.
- Study notes: read this before `aica.c`; it explains why the PCM driver is non-generic and why only one fixed buffer/period scheme is offered.
