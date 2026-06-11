# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_initvals.h

Source group: `group-002754-1b4c2b66961d`
Grouped report: `Docs/researches/groups/group-002754-1b4c2b66961d_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_initvals.h`
This header is a data-only register programming catalog for AR9002-family chips. It defines many `static const u32` tables whose first column is a register address and remaining columns are per-mode values, typically `5G_HT20`, `5G_HT40`, `2G_HT40`, `2G_HT20`, or `allmodes`.

Important symbols/configuration:
- Per-chip baseline tables: `ar9280Modes_9280_2`, `ar9280Common_9280_2`, `ar9285Modes_9285_1_2`, `ar9285Common_9285_1_2`, `ar9287Modes_9287_1_1`, `ar9287Common_9287_1_1`, `ar9271Modes_9271`, `ar9271Common_9271`.
- Variant overlays for gain/power behavior: `*_fast_clock_*`, `*_backoff_*_rxgain_*`, `*_original_rxgain_*`, `*_high_power_tx_gain_*`, `*_original_tx_gain_*`, `*_normal_power_tx_gain_*`.
- Special-purpose tables: `ar9280PciePhy_clkreq_always_on_L1_9280`, `ar9287Common_normal_cck_fir_coeff_9287_1_1`, `ar9287Common_japan_2484_cck_fir_coeff_9287_1_1`, `ar9271Modes_9271_ANI_reg`.

Dependencies and integration role:
- Depends only on `u32` and naming conventions from the driver headers.
- Serves as the hardware initialization payload for MAC/PHY/RF setup; the rest of the driver selects the right table based on silicon revision, band, bandwidth, and power/rxgain policy.

Risks:
- These are effectively firmware-like constants; a wrong word or wrong table choice programs hardware incorrectly.
- Many tables encode near-duplicate address ranges with subtle differences, so revision/mode dispatch must be exact.
- Repeated addresses within a sequence, especially PCIe PHY programming entries, imply ordered writes matter.

Study notes:
- Treat each table as a register script.
- Read by family: baseline/common first, then rxgain/txgain alternatives, then special cases like CCK FIR and ANI.
- The dense address ranges around `0x9800`, `0xa200`, `0xa300`, `0x7800` map to PHY, gain, and analog tuning areas.
