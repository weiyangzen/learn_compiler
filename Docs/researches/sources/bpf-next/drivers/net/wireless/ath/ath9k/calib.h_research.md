# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/calib.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/calib.h`
Declares calibration-related constants, INI-array helpers, calibration state/list structures, NF history storage, and exported calibration APIs. The notable configuration surface is `ATH9K_NF_CAL_HIST_MAX`, `NUM_NF_READINGS`, `AR_PHY_CCA_FILTERWINDOW_LENGTH`, and circular calibration list macros like `INSERT_CAL`. It integrates hardware-specific calibration implementations by standardizing state progression (`CAL_WAITING`/`RUNNING`/`DONE`) and NF history layout across ath9k. Study note: the macros and fixed-size histograms make the data layout part of the contract; callers rely on these exact sizes when iterating chains or rotating lists.
