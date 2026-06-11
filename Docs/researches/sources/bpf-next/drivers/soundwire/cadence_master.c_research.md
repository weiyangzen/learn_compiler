# Research: sources/bpf-next/drivers/soundwire/cadence_master.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/cadence_master.c`
Purpose: Cadence SoundWire master library implementing register programming, IRQ handling, message transport, stream/PDI management, clock-stop/restart, debugfs hooks, and BRA/BPT DMA framing helpers. Important symbols: transport (`cdns_xfer_msg()`, `cdns_xfer_msg_defer()`, `cdns_program_scp_addr()`), IRQ path (`sdw_cdns_irq()`, `cdns_update_slave_status_work()`), initialization/PM (`sdw_cdns_init()`, `sdw_cdns_exit_reset()`, `sdw_cdns_clock_stop()`, `sdw_cdns_clock_restart()`), PDI APIs (`sdw_cdns_pdi_init()`, `sdw_cdns_alloc_pdi()`, `sdw_cdns_config_stream()`), and BRA helpers such as `sdw_cdns_prepare_write_dma_buffer()`. Dependencies: SoundWire core bus ops/status handling, CRC8, debugfs, workqueues, PM runtime, ALSA SoC, and Cadence-specific register layout.

Integration role: reusable master-IP layer for platforms using Cadence hardware; platform drivers supply surrounding glue, while this file provides common MCP/DP/PDI semantics and exported helper symbols. Risks: heavy reliance on hardware self-clearing bits and timeouts makes suspend/reset races subtle; interrupt handling mixes completions, workqueues, and masking, so ordering matters; BPT/BRA helpers do manual buffer packing/checking and are sensitive to size/math errors. Study notes: loopback debugfs can remap source/target PDIs; `interrupt_mask` module param can override normal MCP interrupt policy for debugging.
