# Research: sources/bpf-next/drivers/tty/serial/sunzilog.h

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunzilog.h`
Low-level Zilog register and bitfield header backing `sunzilog.c`. It defines the memory layout for channel A/B, BRG conversion macros, the write/read register numbers, and all line/modem/interrupt/status bits for the Z8530/ESCC family. Integration-wise it is the chip programming ABI used by the driver’s cached register image and MMIO access helpers. Study notes: `R7p` and `FIFOEN` distinguish ESCC extensions from plain Zilog parts, and the legacy `ZS_CLEAR*` macros at the bottom use `sbus_*` helpers and appear historical rather than central to the current implementation.
