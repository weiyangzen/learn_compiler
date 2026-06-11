# Research: sources/bpf-next/drivers/dma/at_hdmac.c

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

## `sources/bpf-next/drivers/dma/at_hdmac.c`
- Purpose: Atmel AHB DMA controller driver supporting memcpy, interleaved, memset, memset SG, slave SG, and cyclic DMA, with linked-list descriptors allocated from DMA pools.
- Important symbols:
  - Hardware descriptor types: `struct at_lli`, `struct atdma_sg`, `struct at_desc`.
  - Prep paths: `atc_prep_dma_memcpy()`, `atc_prep_dma_interleaved()`, `atc_prep_dma_memset()`, `atc_prep_dma_memset_sg()`, `atc_prep_slave_sg()`, `atc_prep_dma_cyclic()`.
  - Execution/completion: `atc_dostart()`, `at_dma_interrupt()`, `atdma_handle_chan_done()`.
  - Residue logic: `atc_get_llis_residue()` uses repeated `DSCR`/`CTRLA` sampling to stabilize active-descriptor accounting.
  - OF integration: `at_dma_xlate()` allocates per-client `at_dma_slave` config and chooses peripheral/interface fields from DT args.
  - Power management: suspend/resume preserves cyclic state and channel config.
- Dependencies: `virt-dma`, DMA pools, clock control, OF/OF-DMA, AT91 DT bindings, raw MMIO, platform IRQ.
- Integration role: capability mask varies by matched SoC data (`at91sam9rl` vs `at91sam9g45`); registers a DMAengine device and optionally an OF DMA controller.
- Risks:
  - Uses busy waits for channel disable and interrupt-status draining.
  - Cyclic suspend/resume depends on consumers pausing channels correctly; driver warns and forces pause otherwise.
  - `BUG_ON()` is still used in slave-channel resource allocation.
  - Residue logic can fail with `-ETIMEDOUT` if descriptor pointer never stabilizes within retry budget.
- Study notes: this is a classic virt-dma wrapper around hardware LLIs; descriptor pools and DT-translated `chan->private` are central to the slave path.
