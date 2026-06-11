# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.c`
- Purpose: SDIO host-interface implementation for ath10k. It handles SDIO/MMC register access, mailbox RX/TX, BMI boot messaging, interrupt flow, async write queuing, sleep state management, crash dumping, probe/remove, and HIF ops wiring.
- Important symbols: low-level accessors `ath10k_sdio_{read,write,read32,write32,readsb,writesb32}`, mailbox RX pipeline `ath10k_sdio_mbox_rx_{alloc,fetch,fetch_bundle,process_packets}`, IRQ path `ath10k_sdio_mbox_proc_pending_irqs`, BMI exchange `ath10k_sdio_bmi_exchange_msg`, async write worker `ath10k_sdio_write_async_work`, HIF ops table `ath10k_sdio_hif_ops`, and crash path `ath10k_sdio_fw_crashed_dump`.
- Configuration/behavior: SDIO CCCR registers are explicitly programmed for drive strength, async IRQ mode, interrupt delay, and block size. Mailbox geometry is derived by `ath10k_sdio_set_mbox_info()` from device ID/chip revision. RX bundling is supported via HTC trailer/lookahead semantics.
- Dependencies: MMC/SDIO core APIs, ath10k core/HTC/HIF/BMI/WMI/mac/debug/coredump helpers, target register/host-interest constants from `targaddrs.h`, and state definitions from `sdio.h`.
- Integration role: this file is the full transport backend for SDIO chips, bridging ath10k core/HIF abstractions to mailbox-based firmware communication and lifecycle management.
- Risks/study notes: concurrency is non-trivial. The code mixes host-claimed SDIO transactions, mutex-protected IRQ shadow registers, spinlock-protected async queues, workqueues, timers, and NAPI. Error handling often starts recovery. Nested `sdio_claim_host()` interactions should be studied carefully because some helpers are called from contexts that already claimed the host.
