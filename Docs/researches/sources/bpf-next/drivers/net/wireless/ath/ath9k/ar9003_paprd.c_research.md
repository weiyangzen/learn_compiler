# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_paprd.c

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_paprd.c`
- Purpose: implements PAPRD (power amplifier predistortion) setup, training, curve generation, and enabling for AR9003 radios.
- Important symbols: `ar9003_paprd_enable()` toggles PAPRD per chain; `ar9003_paprd_init_table()` and `ar9003_paprd_setup_gain_table()` prepare training; `ar9003_paprd_create_curve()` reads channel-info memory and derives the PA table via `create_pa_curve()`; `ar9003_paprd_populate_single_table()` writes the generated table back to hardware. Training power selection is split into `ar9003_get_training_power_2g()` and `_5g()`.
- Dependencies: register definitions from `ar9003_phy.h`, channel/chip revision helpers, `ath9k_hw_apply_txpower()`, rate-mask helpers not shown here (`ar9003_get_paprd_rate_mask_ht20()`, `ar9003_get_paprd_scale_factor()`), and calibration storage in `struct ath9k_hw_cal_data`.
- Integration role: this is the calibration math and hardware programming backend for transmit linearization. It consumes hardware channel statistics, computes fixed-point AM/AM and AM/PM compensation tables, writes them into PAPRD memory, and coordinates target power / gain selection.
- Risks: the algorithm is heavily magic-numbered and fixed-point; failure modes include `-ERANGE`, `-ENOMEM`, `-EINPROGRESS`, and a local `-2`; retraining heuristics are chip-specific (`AR9485`, `AR9330`) and mutate RF tuning registers; several paths assume enough usable bins and valid training data, so low-sample or degenerate captures can abort training.
- Study notes: the training flow is easiest to follow as `init_table` -> `setup_gain_table` -> wait for `ar9003_paprd_is_done()` -> `create_curve` -> `populate_single_table` -> `enable`. `create_pa_curve()` is the main math-heavy routine.
