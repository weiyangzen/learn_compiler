# Research: sources/bpf-next/arch/powerpc/include/asm/async_tx.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/async_tx.h`
Purpose: PowerPC hook for async_tx channel selection, with 440SPe/SP special handling.

Important symbols/configuration: `ppc440spe_async_tx_find_best_channel()` under specific SoCs; otherwise `async_tx_find_channel(...)` maps to `__async_tx_find_channel()`.

Dependencies: DMA engine types and async_tx infrastructure from external includes.

Integration role: Lets arch code override generic channel selection for 440SPe/SP while preserving the generic API shape elsewhere.

Risks: Macro API substitution can hide call signatures; special-case platform path omits dependency argument `dep`.

Study notes: Mostly dispatch glue, not implementation.
