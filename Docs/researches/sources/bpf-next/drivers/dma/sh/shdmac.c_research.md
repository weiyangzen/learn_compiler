# Research: sources/bpf-next/drivers/dma/sh/shdmac.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/shdmac.c`
- **Purpose:** concrete Renesas SuperH DMA Engine driver built on `shdma-base.c`, implementing register access, controller reset, slave lookup/programming, error handling, PM, and IRQ resource parsing.
- **Hardware programming:** `dmae_set_reg()` writes `SAR/DAR/TCR`; `dmae_start()` sets `DE` and interrupt bits; `dmae_init()` programs the default memcpy mode; `dmae_set_chcr()` and `dmae_set_dmars()` apply slave-specific transfer/request routing.
- **`shdma_ops` implementation:** `sh_dmae_start_xfer()`, `sh_dmae_channel_busy()`, `sh_dmae_setup_xfer()`, `sh_dmae_set_slave()`, `sh_dmae_desc_setup()`, `sh_dmae_halt()`, `sh_dmae_chan_irq()`, `sh_dmae_get_partial()`, and `sh_dmae_desc_completed()` are the hardware-specific hooks consumed by the base library.
- **Slave/config lookup:** `dmae_find_slave()` resolves either legacy slave IDs or DT MID/RID values from platform data. `sh_dmae_set_slave()` stores the matched config and device address for later `slave_addr()` use.
- **Error / reset path:** address-error IRQs and NMI notifications both funnel into `sh_dmae_reset()`, which stops the controller, calls shared `shdma_reset()` to flush software state/callbacks, and reinitializes DMAOR/channels.
- **Integration role:** probe wires pdata or OF match data into `shdma_init()`, parses a complicated IRQ topology, creates channels with `shdma_chan_probe()`, registers the DMAengine device, and keeps an RCU-visible global controller list for NMI handling.
- **Visible risks:** IRQ resource parsing is dense and easy to misconfigure; reset-on-error completes queued descriptors rather than retrying them; runtime/system resume must reconstruct per-channel slave settings; the driver relies heavily on platform data correctness for CHCR bit layout and DMARS offsets.
- **Study notes:** read this together with `shdma-base.c`; most lifecycle rules live there, while this file mainly supplies hardware semantics and platform integration.
