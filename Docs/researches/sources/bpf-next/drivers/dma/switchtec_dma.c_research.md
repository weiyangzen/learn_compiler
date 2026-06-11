# Research: sources/bpf-next/drivers/dma/switchtec_dma.c

Source group: `group-001272-d294f231dcad`
Grouped report: `Docs/researches/groups/group-001272-d294f231dcad_research.md`

## `sources/bpf-next/drivers/dma/switchtec_dma.c`
- Purpose: PCI DMAengine driver for Microchip Switchtec switches, exposing a ring-based memcpy engine backed by firmware-programmed submission/completion queues per hardware channel.
- Important symbols: `chan_hw_regs` and `chan_fw_regs` model the BAR layout; `switchtec_dma_hw_se_desc` is a submission entry; `switchtec_dma_hw_ce` is a completion entry; `switchtec_dma_desc` wraps one reusable ring slot; `switchtec_dma_chan` owns SQ/CQ memory, ring indices, locks, and tasklet state.
- Core flow: `switchtec_dma_alloc_desc()` allocates coherent SQ/CQ rings and prebuilds descriptor wrappers; `switchtec_dma_prep_desc()` fills the next free SQ entry and returns with `submit_lock` held; `switchtec_dma_tx_submit()` advances the producer head; `issue_pending()` publishes that head to hardware; completions are drained from CQ by tasklet or `tx_status()`.
- Dependencies/integration: PCI/MSI-X, coherent DMA memory, RCU around hot-unplug-sensitive `pdev` access, DMAengine memcpy-only registration, per-channel IRQs plus a global “channel paused/error” IRQ.
- Visible risks: reused descriptors never clear `desc->hw->ctrl` before OR-ing request flags, so `DFM/LIOF/BRR` bits can leak across submissions; `switchtec_dma_chan_init()` appears to use `FIELD_GET(SE_THRESH_MASK, thresh)` where field encoding would normally require `FIELD_PREP`, so the SE threshold programming looks suspicious; channel teardown via `switchtec_dma_chan_free()` stops hardware and IRQs but does not free SQ/CQ/descriptor storage allocated by `alloc_chan_resources()`, so removal safety depends on clients releasing channels first.
- Study notes: this driver is structurally different from the SoC DMA drivers: it behaves like a queueing device, not a register-per-transfer engine. The interesting pieces are the lock partitioning (`hw_ctrl_lock`, `submit_lock`, `complete_lock`) and out-of-order completion handling with in-order cookie retirement.
