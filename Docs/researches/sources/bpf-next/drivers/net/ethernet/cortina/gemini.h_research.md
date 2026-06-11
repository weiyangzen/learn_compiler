# Research: sources/bpf-next/drivers/net/ethernet/cortina/gemini.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cortina/gemini.h`
Purpose: Gemini hardware register map, interrupt bits, queue header layouts, descriptor formats, and software helper macros.
Important symbols/configuration: global/GMAC register offsets, queue-ID constants, RW pointer macros, interrupt bit definitions, packed unions for DMA control, queue base/size, TX/RX descriptors, GMAC config/status/filter registers, and non-TOE queue headers. Descriptor/control bit names such as `TSS_*`, `SOF_BIT`, `EOF_BIT`, RX checksum/status enums, and `CONFIG0_*` constants define the hardware ABI used throughout `gemini.c`.
Dependencies/integration: this header is the single hardware definition source for the Gemini driver.
Risks: extensive union/bitfield use assumes compiler layout compatible with intended 32-bit register views; the code mostly writes/reads `bits32`, mitigating some risk. Wrong constants here would break every DMA/register operation.
Study notes: when reading `gemini.c`, this header is essential for decoding descriptor word fields and interrupt routing decisions.
