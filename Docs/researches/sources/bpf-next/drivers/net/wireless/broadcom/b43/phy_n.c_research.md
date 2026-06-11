# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_n.c

Source group: `group-002776-a2224283d065`
Grouped report: `Docs/researches/groups/group-002776-a2224283d065_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_n.c`

This is the main N-PHY implementation for the `b43` Broadcom wireless driver. It owns PHY/radio bring-up, RF sequencing, channel programming, RSSI/IQ calibration, TX power control, sample playback, and the exported `b43_phyops_n` operations table used by the wider driver.

Important symbols and structure:
- Small local structs model TX gain state and calibration data: `nphy_txgains`, `nphy_iqcal_params`, `nphy_iq_est`.
- RF control is split by PHY generation: generic `b43_nphy_rf_ctl_override`, rev7-specific `b43_nphy_rf_ctl_override_rev7`, and many `rev19` stubs.
- Radio families are handled separately: `b43_radio_2055_*`, `b43_radio_2056_*`, `b43_radio_2057_*`, each with distinct init/setup/calibration flows.
- Init/channel paths are centralized in `b43_phy_initn()`, `b43_nphy_set_channel()`, `b43_nphy_channel_setup()`, and `b43_phyops_n`.
- Calibration/power-control logic is extensive: RSSI (`b43_nphy_rssi_cal*`), TX IQ/LO (`b43_nphy_cal_tx_iq_lo()`), RX IQ (`b43_nphy_cal_rx_iq()`), saved calibration cache (`b43_nphy_save_cal()` / `restore_cal()`), and TX power table/control setup (`b43_nphy_tx_power_ctl_*`).

Dependencies and integration role:
- Relies heavily on driver-local register helpers and tables from `b43.h`, `phy_n.h`, `tables_nphy.h`, `radio_2055.h`, `radio_2056.h`, `radio_2057.h`, and `ppr.h`.
- Uses Linux timing/allocation/math helpers such as `msleep`, `udelay`, `usleep_range`, `kcalloc`, `clamp_val`, `int_sqrt`, and `cordic_calc_iq`.
- Reads board-specific policy from SPROM (`boardflags*`, FEM settings, PA parameters, TX power tables) and bus-specific PMU/GPIO hooks from BCMA/SSB code.
- Integrates tightly with MAC control and channel state via `b43_mac_suspend/enable`, `b43_switch_channel`, `b43_current_band`, `cfg80211_get_chandef_type`, and shared memory updates.

Risks and visible gaps:
- Rev19+ support is largely unimplemented: multiple key paths are `TODO` or early-return, including RF overrides, RSSI select/calibration, gain-control workarounds, TX calibration setup, channel setup, and RF kill behavior.
- `b43_nphy_rev3_cal_rx_iq()` is a stub returning `-1`, so rev3+ RX IQ calibration currently cannot complete through this path.
- Several timeout-based hardware sequences log errors but otherwise continue, which may leave partially programmed radio/PHY state.
- `b43_nphy_load_samples()` looks suspicious: `data[i] = (samples[i].i & 0x3FF << 10);` is precedence-sensitive and likely does not pack I/Q bits as intended.
- The file contains many magic register values and chip/revision conditionals; correctness depends on exact hardware revision matching and table content.
- There are a few obviously incomplete branches marked `TODO` in critical flows such as workarounds, sample playback LPF override, periodic calibration, and spur avoidance.

Study notes:
- Read this file by subsystem, not top-to-bottom: RF override helpers, radio-family setup, sample/RSSI calibration, TX power, init, then channel switching.
- PHY revision and radio revision are the main axes of behavior; most logic forks on `phy->rev`, `phy->radio_rev`, current band, and 20/40 MHz mode.
- The saved-state arrays in calibration helpers are important for reasoning about side effects; many routines temporarily force RF/AFE state, then restore it manually.
- `b43_phy_initn()` is the best entry point for understanding overall sequencing: tables/init, workarounds, TX power setup, RSSI calibration, IQ calibration, coefficient programming, then final runtime settings.
