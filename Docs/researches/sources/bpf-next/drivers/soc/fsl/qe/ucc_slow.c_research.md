# Research: sources/bpf-next/drivers/soc/fsl/qe/ucc_slow.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/ucc_slow.c`
- Purpose: QE UCC-slow initialization/teardown and basic Tx control helpers for slow protocols.
- Important symbols/config: `ucc_slow_init()`, `ucc_slow_free()`, `ucc_slow_{enable,disable,stop_tx,restart_tx,graceful_stop_tx}()`, `ucc_slow_get_qe_cr_subblock()`; allocates PRAM and BD rings in MURAM and programs GUMR/function-code/base registers.
- Dependencies/integration: relies on QE command interface, MURAM allocators, and UCC mux helpers. Caller supplies protocol-specific `struct ucc_slow_info`.
- Risks/study notes: only NMSI clock muxing is handled here when `!us_info->tsa`; TSA-specific routing is elsewhere. Error handling is conventional but this remains a legacy low-level API with many caller obligations.
