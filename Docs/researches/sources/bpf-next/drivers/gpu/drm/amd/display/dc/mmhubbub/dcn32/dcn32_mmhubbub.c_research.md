# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.c`
- Purpose: DCN3.2 MMHUBBUB variant, extending the writeback interface with a warmup engine and updated arbitration programming.
- Key symbols: `mmhubbub32_warmup_mcif()`, `mmhubbub32_config_mcif_buf()`, `mmhubbub32_config_mcif_arb()`, `dcn32_mmhubbub_construct()`.
- Dependencies: reuses DCN2.0 helpers for enable/disable/IRQ/dump, but switches to `dcn30_mmhubbub` container/layout.
- Integration/risk/study notes: warmup programs a memory walk and waits for a software interrupt bit; any incorrect region size or increment would affect prefetch behavior rather than visible link state. Arbitration comments show changed slice sizes relative to DCN2.0.
