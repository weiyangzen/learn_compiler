# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.c

Source group: `group-002723-387febb9334c`
Grouped report: `Docs/researches/groups/group-002723-387febb9334c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.c`
Purpose: chip-family-specific hardware description and low-level helper implementation. This file defines register maps, CE register layouts, chip capability tables, selected `hw_ops` callbacks, coverage-class register programming, QCA6174 PLL bring-up, and segmented diagnostic firmware download helpers.

Important symbols/configuration:
- Static chip descriptors: `qca988x_regs`, `qca6174_regs`, `qca99x0_regs`, `qca4019_regs`, `wcn3990_regs`; `qca*values`, `wcn3990_values`; `wcn3990_ce_regs`, `qcax_ce_regs`.
- Runtime helpers: `ath10k_hw_fill_survey_time()`, `ath10k_hw_diag_fast_download()`, `ath10k_hw_qca988x_set_coverage_class()`, `ath10k_hw_qca6174_enable_pll_clock()`.
- RSSI/HTT completion helpers: `ath10k_htt_tx_rssi_enable()`, `ath10k_htt_tx_rssi_enable_wcn3990()`, `ath10k_get_htt_tx_data_rssi_pad()`.
- Exported behavior is wrapped in `qca988x_ops`, `qca99x0_ops`, `qca6174_ops`, `qca6174_sdio_ops`, and `wcn3990_ops`.

Dependencies/integration:
- Relies on register definitions from `hw.h`, BMI register/memory access, HIF read/write/diag APIs, WMI debuglog control, and HTT completion structures.
- Feeds probe/init code with chip-specific constants and runtime callbacks.
- `ath10k_is_rssi_enable()` and pad-byte logic are used by HTT RX/TX completion parsing; CE register tables are used by bus/CE code not shown here.

Risks:
- PLL initialization is explicitly sequence-sensitive and busy-waits on hardware state; refactoring risk is high.
- Coverage class writes override firmware-managed MAC timing registers and depend on firmware resets being noticed through debug logging.
- Segmented diagnostic download mutates `CPU_ADDR_MSB` and handles 1 MiB windows manually; wrong address arithmetic would corrupt target memory.
- Survey wraparound handling is chip-specific and may intentionally drop busy-time reporting in one wraparound mode.

Study notes:
- Distinguish three descriptor layers: `hw_regs` for SoC/MMIO addresses, `hw_values` for general capabilities, and `hw_ce_regs` for CE block layout.
- `hw_ops` is the dynamic hook surface actually consumed elsewhere; most other tables are passive data.
