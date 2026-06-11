## `sources/bpf-next/drivers/net/wireless/ath/ath5k/phy.c`

- Purpose: main ATH5K PHY/RF control implementation. It owns channel programming, RF-bank setup, RF gain optimization, PHY calibrations, spur mitigation, antenna policy, and TX power-table generation/programming.
- Important symbols and flows:
  - Channel/radio helpers: `ath5k_hw_radio_revision()`, `ath5k_channel_ok()`, `ath5k_hw_channel()`, plus chip-specific synthesizer encoders `ath5k_hw_rf5110_channel()`, `ath5k_hw_rf5111_channel()`, `ath5k_hw_rf5112_channel()`, `ath5k_hw_rf2425_channel()`.
  - RF-bank mutation engine: `ath5k_hw_rfb_op()` is the central bitfield read/write helper over `ah->ah_rf_banks`; `ath5k_hw_rfregs_init()` selects per-radio RF register maps / init buffers and patches EEPROM-derived OB/DB/XPD/gain values before writing banks to hardware.
  - Calibration paths: `ath5k_hw_phy_calibrate()` dispatches RF5110 full calibration vs RF511x I/Q + noise-floor + optional gain-F probe; `ath5k_hw_update_noise_floor()` maintains a moving NF history and writes median NF back into `AR5K_PHY_NF`.
  - TX power pipeline: interpolation helpers feed `ath5k_setup_channel_powertable()`, which builds PCDAC/PDADC tables from EEPROM pier data, then `ath5k_hw_txpower()` writes per-channel tables and per-rate limits.
  - Reset/init entrypoint: `ath5k_hw_phy_init()` sequences fast-channel-switch handling, TX power setup, OFDM timing, RF gain init, RF bank writes, channel programming, AGC/NF/IQ calibration startup, and antenna restore.
- Dependencies/configuration:
  - Heavy use of register definitions/macros from `reg.h` and helper macros such as `AR5K_REG_WRITE_BITS`, `AR5K_REG_ENABLE_BITS`, `AR5K_REG_SM`.
  - Depends on EEPROM-derived calibration/state in `ah->ah_capabilities.cap_eeprom`, RF buffer metadata from `rfbuffer.h`, and gain ladders/tables from `rfgain.h`.
  - Behavior is strongly versioned by `ah->ah_version`, `ah->ah_radio`, `ah->ah_radio_5ghz_revision`, `ah->ah_phy_revision`, `ah->ah_bwmode`, and channel mode/band.
- Integration role: this is the hardware-facing half of radio bring-up. MAC queue code can only transmit reliably after this file has selected the channel, loaded RF/PHY tables, and calibrated gain/noise/power state.
- Risks:
  - Dense chipset/revision branching; small mistakes can silently affect only one radio family or bandwidth mode.
  - Many calculations use packed bitfields, half/quarter-dB units, bitswaps, and EEPROM back-mappings; unit confusion is an obvious maintenance hazard.
  - `ath5k_hw_rfregs_init()` unconditionally computes `g_step = &go->go_step[...]` even though `go` is only assigned for some radios in the visible code, so correct behavior relies on surrounding assumptions/state.
  - Fast channel switching skips most init and depends on RF bus grant plus existing state being valid.
- Study notes:
  - Read this file in four passes: channel setup, calibration, TX power, then `ath5k_hw_phy_init()`.
  - Track data ownership through `ah->ah_rf_banks`, `ah->ah_gain`, `ah->ah_nfcal_hist`, and `ah->ah_txpower`; those structs are the persistent state machines behind most helpers.
  - The comments are unusually valuable here; many algorithms are reverse-engineered and the prose often explains intent better than register names do.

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

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/reg.h`

- Purpose: master ATH5K register map and bitfield catalog for MAC DMA, PCU, QCU/DCU, EEPROM, GPIO, PCI/PCIe, PHY, RF-buffer, power-control, and platform-specific reset blocks across AR5210/5211/5212-era hardware.
- Important symbols/configuration:
  - Version-aware register aliases are pervasive, for example `AR5K_BEACON`, `AR5K_DIAG_SW`, `AR5K_USEC`, `AR5K_RX_FILTER`, `AR5K_PCU`-range addresses, and EEPROM access macros that branch on `ah->ah_version`.
  - QCU/DCU blocks define the queue programming surface consumed by `qcu.c`: `AR5K_QUEUE_TXDP`, `AR5K_QUEUE_CBRCFG`, `AR5K_QUEUE_RDYTIMECFG`, `AR5K_QUEUE_MISC`, `AR5K_QUEUE_STATUS`, `AR5K_QUEUE_DFS_LOCAL_IFS`, `AR5K_QUEUE_DFS_RETRY_LIMIT`, `AR5K_QUEUE_DFS_MISC`, `AR5K_DCU_GBL_IFS_*`.
  - PHY/RF blocks define the programming surface consumed by `phy.c`: `AR5K_PHY_*`, `AR5K_RF_BUFFER*`, PAPD, IQ calibration, spur masks, NF/AGC, TX power tables, and PDADC/PCDAC tables.
  - Comments capture semantic uncertainty, chipset differences, and guessed meanings; that context is part of the practical interface here.
- Dependencies/integration role:
  - Includes `../reg.h`, so this file extends a broader Atheros register/macro layer rather than standing alone.
  - It is the shared ABI between driver logic and device MMIO space; nearly every hardware-facing ATH5K source depends on these offsets and masks matching silicon behavior exactly.
- Risks:
  - Large numbers of aliases reuse the same address for different chips/functions; wrong `ah->ah_version` or radio-family assumptions will program the wrong block.
  - Several comments explicitly mark uncertain meanings, so some names are descriptive conventions rather than authoritative hardware specs.
  - There is at least one visible macro typo risk: `AR5K_RATE_ACKSIFS(_n)` uses `AR5K_RATE_ACKSIFS_BSE`, which is not defined in the visible file.
  - Bitfield packing is dense and error-prone; many masks have paired `_S` shift macros and expect consistent use with `AR5K_REG_SM/MS`.
- Study notes:
  - Read this as a hardware reference, not narrative code. Group it by subsystem: DMA/interrupts, QCU/DCU, PCU, PHY/RF.
  - When tracing behavior in `phy.c` or `qcu.c`, search register names here first; the comments often explain intent or chip-specific caveats that the call sites omit.
