# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_isadma.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_isadma.c`
Purpose: Optional ISA DMA support layer for Lab-PC boards, split out behind `CONFIG_COMEDI_NI_LABPC_ISADMA`. It provides DMA sizing, programming, draining, and interrupt-status handling.

Important symbols/configuration: `LABPC_ISADMA_BUFFER_SIZE` is fixed at `0xff00`. `labpc_suggest_transfer_size()` targets roughly one-third-second DMA fills based on conversion period. `labpc_setup_dma()` sizes and programs the buffer and sets `CMD3_DMAEN | CMD3_DMATCINTEN` in the caller’s shadow state; `labpc_drain_dma()` converts terminal-count residue into sample counts and pushes samples into the Comedi buffer.

Dependencies/integration: Uses `comedi_isadma` and the shared `labpc_private` state from `ni_labpc.h`. The common interrupt handler delegates to `labpc_handle_dma_status()` when `current_transfer == isa_dma_transfer`.

Risks/study notes: Only DMA channels 1 and 3 are accepted in `labpc_init_dma_chan()`. `labpc_drain_dma()` assumes external-stop is the only case where DMA residue is expected; that assumption is central to correct leftover sizing.
