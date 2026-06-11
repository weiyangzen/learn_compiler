# Research: sources/bpf-next/drivers/mmc/host/sdhci-uhs2.c

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-uhs2.c`
- Purpose: Generic UHS-II support layer for SDHCI hosts, adding UHS-II register programming, capability discovery, request/interrupt handling, reset/power/timeout logic, and host registration hooks.
- Important symbols:
  - `sdhci_uhs2_reset`, `sdhci_uhs2_set_power`, `sdhci_uhs2_set_timeout`, `sdhci_uhs2_irq`, `sdhci_uhs2_add_host`, `sdhci_uhs2_remove_host` are exported integration points.
  - `sdhci_uhs2_control()` dispatches UHS-II operations (`UHS2_PHY_INIT`, `UHS2_SET_CONFIG`, clock toggles, dormant check, IOS apply).
  - Request path replaces standard SD flow with `sdhci_uhs2_request`, `sdhci_uhs2_send_command`, UHS-II packet emission, and custom completion/error handling.
- Configuration and protocol handling:
  - Capability parsing reads `SDHCI_UHS2_CAPS_PTR` and populates `mmc->uhs2_caps`.
  - IOS setup toggles `SDHCI_CTRL_UHS2`/`SDHCI_CTRL_UHS2_ENABLE`, powers VDD/VDD2, configures UHS-II timeout fields, and uses 1.8V-only `VDD2`.
  - UHS-II command path serializes packet header/arg/payload into `SDHCI_UHS2_CMD_PACKET`, with special flags for abort, dormant, CMD12, DMA, half duplex, block/byte mode.
- Dependencies and integration:
  - Sits between MMC core and `sdhci_host`; relies on generic helpers like `sdhci_set_ios_common`, `sdhci_prepare_dma`, `sdhci_finish_mrq`, `sdhci_setup_host`, and the host’s existing IRQ/workqueue plumbing.
  - Uses regulator helpers for `vmmc`/`vqmmc2`; UHS-II support is only enabled if `caps1` advertises it and the host is in v4 mode.
  - Hooks `host->complete_work_fn` and `host->thread_irq_fn`, so UHS-II materially alters completion and threaded IRQ behavior.
- Risks and sharp edges:
  - Error/reset logic is split between SDHCI interrupts and UHS-II error registers; ordering mistakes would leak DMA mappings or leave `host->cmd`/`host->data_cmd` inconsistent.
  - Timeouts are hand-derived from `host->timeout_clk`; bad clock reporting affects both command-response and deadlock timers.
  - Request flow assumes UHS-II-specific packet structure in `cmd->uhs2_cmd`; malformed payload length or endianness would break transactions.
  - Several loops poll controller state with fixed deadlines; slow or noncompliant hardware can fall into reset-heavy recovery.
- Study notes:
  - Read in this order: `sdhci_uhs2_add_host()` → `sdhci_uhs2_host_ops_init()` → `sdhci_uhs2_control()` → request/IRQ paths.
  - The code clearly separates UHS-II transport from legacy SDHCI by checking `mmc_card_uhs2()` at nearly every public entrypoint.
  - `sdhci_uhs2_request_done()` is a good focal point for lifetime/error handling because it unmaps DMA and decides reset scope.
