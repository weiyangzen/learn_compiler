# Research: sources/bpf-next/drivers/nvmem/an8855-efuse.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/an8855-efuse.c`
Purpose: exposes Airoha AN8855 switch eFuses through the generic NVMEM provider API.

Important symbols: `an8855_efuse_read()` performs `regmap_bulk_read()` from `AN8855_EFUSE_DATA0 + offset`; `an8855_efuse_probe()` registers a 50-word, 32-bit-stride NVMEM device named `an8855-efuse`.

Dependencies/integration: depends on parent MFD/device already exporting a `regmap`; integrates purely as an NVMEM provider with no custom cells/layout logic.

Risks/study notes: provider assumes aligned 32-bit accesses because `stride`/`word_size` are `sizeof(u32)` and read count is `bytes / sizeof(u32)`. If consumers request unaligned sizes, enforcement comes from the core.
