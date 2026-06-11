# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.c

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.c`
Purpose: main legacy B43 G-PHY implementation for 802.11g-era hardware, covering init, channel switching, TX power control, LO/NRSSI calibration, interference mitigation, and rfkill/channel ops.

Important symbols/configuration:
- Static calibration/data tables: `b43_tssi2dbm_g_table`, `b43_radio_channel_codes_bg`.
- TX power path: `b43_set_txpower_g`, `b43_gphy_tssi_power_lt_init`, `b43_gphy_gain_lt_init`, `b43_gphy_op_recalc_txpower`, `b43_gphy_op_adjust_txpower`.
- NRSSI path: `b43_calc_nrssi_offset`, `b43_calc_nrssi_slope`, `b43_calc_nrssi_threshold`, `b43_nrssi_*`.
- Interference mitigation: `_stack_save/_stack_restore`, `b43_radio_interference_mitigation_enable/disable`.
- Radio/PHY init: `b43_radio_init2050`, `b43_phy_initb5`, `b43_phy_initb6`, `b43_phy_initg`, `b43_phy_init_pctl`.
- Integration surface: `const struct b43_phy_operations b43_phyops_g`.

Dependencies:
- Relies heavily on `b43.h`, `phy_g.h`, `phy_common.h`, `lo.h`, `main.h`, `wa.h`.
- Uses shared driver helpers for MMIO/PHY/radio/SHM/table access, dummy transmissions, MAC suspend/enable, board/SPROM flags, and LO calibration.
- Behavior is keyed by `phy->rev`, `phy->analog`, `phy->radio_ver/rev`, board vendor/type, and SPROM PA/TSSI/max-power fields.

Integration role:
- This is the concrete ops backend for classic G-PHY devices.
- It bridges board/SPROM data into runtime attenuation/TSSI state and firmware-visible SHM/OFDM tables.
- Periodic hooks (`pwork_15sec`, `pwork_60sec`) maintain ACI/LO/NRSSI state after init.

Risks:
- Very stateful register save/restore flows; calibration code touches many PHY/radio registers and is error-prone if interrupted.
- Dense revision-specific branching; behavior differs materially across revs/radios.
- Several explicit `TODO`/`FIXME` paths remain, especially ACI periodic work and some TX/NRSSI comments.
- Magic constants dominate; correctness depends on undocumented hardware sequencing and timing (`udelay/msleep`).

Study notes:
- Best entry path is `b43_gphy_op_allocate` -> `prepare_structs` -> `prepare_hardware` -> `b43_phy_initg`.
- For power control, trace SPROM ingestion in `b43_gphy_init_tssi2dbm_table` and adjustment flow through `recalc_txpower`.
- For legacy RF bring-up, `b43_radio_init2050` is the key calibration routine.
