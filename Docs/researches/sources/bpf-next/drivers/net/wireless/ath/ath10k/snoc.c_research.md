# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.c`
- Purpose: SNOC transport backend for WCN3990-class devices. It defines copy-engine topology, service-to-pipe mapping, power/QMI bring-up, IRQ/NAPI processing, DMA-backed RX/TX handling, modem notifier behavior, firmware memory setup, and crash dumping.
- Important symbols: CE config tables `host_ce_config_wlan`, `target_ce_config_wlan`, service map `target_service_to_ce_map_wlan`, RX/TX callbacks like `ath10k_snoc_htc_rx_cb`/`ath10k_snoc_htt_tx_cb`, HIF ops `ath10k_snoc_hif_ops`, firmware indication entry `ath10k_snoc_fw_indication`, and probe/remove helpers.
- Configuration: this backend is hard-wired around `ATH10K_HW_WCN3990`, 35-bit DMA, 1 MiB MSA, 12 CE pipes, and explicit shadow register mappings. DT properties drive quirks, firmware-name override, XO calibration data, regulators/clocks, and reserved-memory selection.
- Dependencies: copy-engine layer (`ce.h`), QMI control path, power sequencing, regulators, clocks, IOMMU, reserved memory, remoteproc SSR notifier APIs, and ath10k core/coredump/debug/HTC/HIF.
- Integration role: this is the bus implementation for on-SoC Qualcomm SNOC devices. It owns transport resource setup, CE buffering, host/target CE agreement, firmware-side QMI enable/disable, and recovery signaling into the generic ath10k core.
- Risks/study notes: heavy platform coupling. Correctness depends on CE table coherence across host config, target config, and service map. There are multiple recovery-related flags (`CRASH_FLUSH`, `RECOVERY`, modem stopped) and different shutdown branches; mis-sequencing can leak IRQs, DMA mappings, or firmware state. `mapped_mem_size` in `ath10k_snoc::fw` is used in deinit but is not populated in this file, which is worth tracing.
