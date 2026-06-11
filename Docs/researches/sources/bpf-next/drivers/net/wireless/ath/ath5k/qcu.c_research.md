# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/qcu.c

Source group: `group-002748-c6ddf4853eb2`
Grouped report: `Docs/researches/groups/group-002748-c6ddf4853eb2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/qcu.c`

- Purpose: programs ATH5K transmit queue behavior for QCU/DCU-capable chips and provides a small AR5210 fallback path without QCU/DCU.
- Important symbols and flows:
  - Queue lifecycle: `ath5k_hw_setup_tx_queue()`, `ath5k_hw_set_tx_queueprops()`, `ath5k_hw_get_tx_queueprops()`, `ath5k_hw_release_tx_queue()`.
  - Queue validation/normalization: `ath5k_cw_validate()` clamps contention windows to “power-of-two minus one” form and caps at `1023`; `tqi_aifs` is capped at `0xFC` to avoid DCU hangs.
  - Per-queue hardware programming: `ath5k_hw_reset_tx_queue()` writes local IFS, retry limits, CBR/ready-time/burst parameters, queue-type-specific beacon/CAB/UAPSD settings, then updates secondary interrupt-mask registers and QCU-to-DCU mapping.
  - Global timing: `ath5k_hw_set_ifs_intervals()` computes slot/SIFS/EIFS values from current band, current bandwidth mode, and lowest supported rate, then writes either AR5210 PCU registers or AR5211+ DCU global IFS registers.
  - Top-level init: `ath5k_hw_init_queues()` resets all active queues, enables turbo timing when in 40 MHz mode, and ensures IFS timing is initialized.
- Dependencies/configuration:
  - Uses queue/register constants from `reg.h` plus queue metadata in `struct ath5k_txq_info` and capability counts in `ah->ah_capabilities.cap_queues`.
  - Pulls PHY/mode context from `ah->ah_current_channel`, `ah->ah_bwmode`, and `ah->sbands` when computing EIFS/ACK timing.
  - Interrupt state is accumulated in software bitmasks such as `ah->ah_txq_imr_txok` and then flushed into `SIMR0..4`/`TXNOFRM`.
- Integration role: this is the MAC transmit scheduler configuration layer that sits between higher-level driver queue policy and raw register programming. PHY init provides timing primitives; this file turns them into per-AC/per-beacon queue behavior.
- Risks:
  - AR5210 and AR5211+ diverge heavily; callers must respect capability counts and version-specific queue IDs.
  - `ath5k_hw_reset_tx_queue()` mixes `AR5K_REG_ENABLE_BITS()` with some plain `ath5k_hw_reg_write()` calls on `AR5K_QUEUE_DFS_MISC(queue)`, which is easy to misuse because writes can replace bits set earlier in the function.
  - `ath5k_hw_num_tx_pending()` returns boolean-like values through a `u32` API for some cases, so callers need to treat “nonzero means still active/pending” carefully.
- Study notes:
  - Start from `ath5k_hw_setup_tx_queue()` to understand queue ID allocation, then read `ath5k_hw_reset_tx_queue()` side by side with the QCU/DCU register definitions in `reg.h`.
  - Beacon/CAB handling is the most specialized logic; it is the clearest example of how QCU scheduling and DCU arbitration are composed.
