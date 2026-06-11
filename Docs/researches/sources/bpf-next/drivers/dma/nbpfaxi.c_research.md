# Research: sources/bpf-next/drivers/dma/nbpfaxi.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/nbpfaxi.c`
Renesas NBPFAXI64 DMAengine driver with RAM-resident linked descriptors, supporting memcpy and slave SG transfers over DT-selected terminals/request-line modes.

- Important symbols/config:
  `struct nbpf_link_reg` is the packed hardware link descriptor ABI.
  `struct nbpf_desc` is the dmaengine-visible descriptor; it owns a list of `struct nbpf_link_desc` segment wrappers and tracks total length / user ACK state.
  `struct nbpf_channel` maintains free/queued/active/done descriptor lists plus per-channel slave config and IRQ/tasklet state.
  `nbpf_cfg[]` maps compatible strings to channel count and internal buffer size.
- Dependencies/integration:
  Registered as both platform driver and DT DMA controller; `nbpf_of_xlate()` consumes two cells: terminal and request-line flags.
  Exposes `device_prep_dma_memcpy`, `device_prep_slave_sg`, `device_config`, `device_pause`, `device_terminate_all`, and uses shared or per-channel IRQ topologies.
- Risks:
  Descriptor/page allocation is sophisticated and lock-sensitive; `nbpf_desc_get()` deliberately drops/reacquires locks and retries if pools were consumed.
  Error IRQ handling aborts all queued work on the channel with no callbacks.
  Visible bug in `nbpf_desc_page_alloc()` cleanup: `dma_unmap_single(... sizeof(hwdesc) ...)` uses pointer size, not descriptor size.
  Transfer setup heavily depends on width/burst heuristics in `nbpf_prep_one()`; partial/unknown-length receive devices are explicitly called out as tricky.
- Study notes:
  `nbpf_prep_one()` is the core hardware policy function: it selects addressing modes, source/destination transfer sizes, block mode, SBE, and interrupt masking.
  Completion ownership is split: hard IRQ moves the running descriptor to `done`, tasklet finalizes cookies/callbacks and waits for user ACK before recycling.
