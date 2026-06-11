# Research: sources/bpf-next/sound/soc/codecs/adau17x1.h

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau17x1.h`
Purpose: shared public/private definitions for ADAU17x1-family drivers.

Important symbols/configuration: chip-type enum, PLL/sysclk source enums, `struct adau` state container, exported helper prototypes, common DAI ops declaration, and the shared register/bit definitions for clocking, serial ports, converters, DSP routing, and control pads.

Dependencies/integration: included by both common and chip-specific source files; establishes the ABI between transport glue, core probe paths, and shared helpers.

Risks: `struct adau` is mutable shared state across many code paths; any field contract change affects multiple drivers.

Study notes: the register map constants explain most of the magic numbers used across `adau1761.c`, `adau1781.c`, and `adau17x1.c`.
