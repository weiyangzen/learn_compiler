# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_aic.h

Source group: `group-002755-89045006368c`
Grouped report: `Docs/researches/groups/group-002755-89045006368c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_aic.h`
Purpose: public constants, small data structures, state enum, and function prototypes for AR9003 AIC support.

Important symbols/configuration:
- Table and encoding bounds:
  - `ATH_AIC_MAX_COM_ATT_DB_TABLE`, `ATH_AIC_MAX_AIC_LIN_TABLE`
  - `ATH_AIC_MIN_ROT_*`, `ATH_AIC_MAX_ROT_*`
  - SRAM offsets: `ATH_AIC_SRAM_GAIN_TABLE_OFFSET`, `ATH_AIC_SRAM_CAL_OFFSET`, `ATH_AIC_SRAM_OFFSET`
- Control constants:
  - `ATH_AIC_SRAM_AUTO_INCREMENT`
  - `ATH_AIC_BT_JUPITER_CTRL`
  - `ATH_AIC_BT_AIC_ENABLE`
- `enum aic_cal_state`: `IDLE`, `STARTED`, `DONE`, `ERROR`.
- `struct ath_aic_sram_info`: decoded SRAM fields used by post-processing.
- `struct ath_aic_out_info`: signed linearized direct/quadrature path gains.
- Public entry points: `ar9003_aic_calibration`, `ar9003_aic_start_normal`, `ar9003_aic_cal_reset`, `ar9003_aic_calibration_single`.

Dependencies/integration role:
- Included by `ar9003_aic.c` and any caller managing AIC calibration lifecycle.
- Assumes `struct ath_hw` is declared elsewhere.

Risks:
- Constants tightly encode hardware SRAM layout and attenuation ranges; mismatches with `reg_aic.h` bitfields would break reconstruction logic.
- The API surface is small, but all semantics depend on external `ath_hw` state and coexistence configuration.

Study notes:
- This header is the compact map for understanding the `.c` file: sizes, offsets, lifecycle states, and decoded SRAM field semantics all live here.
