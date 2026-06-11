# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.c`
- Purpose: DCN2.0 implementation of MCIF writeback/MMHUBBUB programming for display writeback buffers, arbitration, interrupts, and frame dumps.
- Key symbols: `mmhubbub2_config_mcif_buf()`, `mmhubbub2_config_mcif_arb()`, `mmhubbub2_config_mcif_irq()`, `mmhubbub2_enable_mcif()`, `mmhubbub2_disable_mcif()`, `mcifwb2_dump_frame()`, `dcn20_mmhubbub_construct()`.
- Dependencies: register programming helpers/macros plus `mcif_wb` abstraction. Address packing uses `MCIF_ADDR`/`MCIF_ADDR_HIGH`.
- Integration/risk/study notes: this is hardware-near code; pitches and sizes are expected to be 256-byte aligned, and warmup pitch defaults are encoded in comments. The dump path memcpy’s raw planes after SW locking buffers, so it is a diagnostic interface coupled to buffer layout assumptions.
