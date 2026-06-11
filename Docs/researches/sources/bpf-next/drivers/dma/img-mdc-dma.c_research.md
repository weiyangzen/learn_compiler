# Research: sources/bpf-next/drivers/dma/img-mdc-dma.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/img-mdc-dma.c`
Purpose: dmaengine driver for the IMG multi-threaded DMA controller, supporting memcpy, slave SG, and cyclic list-based transfers.

Important symbols/configuration:
- Hardware register/bit definitions for per-channel and global MDC blocks.
- Descriptor types: `mdc_hw_list_desc` models hardware list nodes; `mdc_tx_desc` wraps a linked list plus transfer metadata; `mdc_chan` and `mdc_dma` hold per-channel/global state.
- Prep entry points: `mdc_prep_dma_memcpy()`, `mdc_prep_dma_cyclic()`, `mdc_prep_slave_sg()`.
- `mdc_list_desc_config()` computes descriptor fields, burst sizes, and width encodings.
- Runtime/IRQ flow: `mdc_issue_desc()`, `mdc_chan_irq()`, `mdc_get_new_events()`, `mdc_tx_status()`, `mdc_terminate_all()`.

Dependencies:
- Uses `virt-dma` helpers for queueing/completion and a DMA pool for hardware list nodes.
- Integrates with OF DMA via `mdc_of_xlate()`, runtime PM, clocks, syscon/regmap for SoC-specific channel routing.
- SoC hooks in `mdc_dma_soc_data` currently support Pistachio routing.

Integration role:
- Converts dmaengine API requests into hardware-linked list execution and IRQ-driven progression.
- The OF translator ties DMA specifier args to channel/peripheral/thread selection.

Risks:
- `mdc_prep_dma_cyclic()` uses `if (!buf_len && !period_len)`; that rejects only both-zero, so zero `period_len` with nonzero `buf_len` would reach `DIV_ROUND_UP(period_len, ...)` and is unsafe.
- Residue calculation in `mdc_tx_status()` is subtle and depends on command-loaded vs completed bookkeeping.
- Non-cyclic completion starts the next descriptor inside IRQ handling; ordering bugs would affect queue draining.

Study notes:
- Hardware uses one interrupt for “list loaded” before real completions; `cmd_loaded` exists solely to model that.
- List descriptors are chained in CPU memory, but `node_addr` is the hardware-visible next pointer.
