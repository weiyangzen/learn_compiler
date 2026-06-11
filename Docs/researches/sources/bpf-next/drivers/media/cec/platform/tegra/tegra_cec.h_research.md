# Research: sources/bpf-next/drivers/media/cec/platform/tegra/tegra_cec.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/tegra/tegra_cec.h`
- Purpose: Tegra CEC register offsets, field masks, and timing-shift constants.
- Important symbols: `TEGRA_CEC_HW_CONTROL`, `TEGRA_CEC_TX_REGISTER`, `TEGRA_CEC_RX_REGISTER`, `TEGRA_CEC_INT_STAT/MASK`, `TEGRA_CEC_HWCTRL_RX_LADDR`, `TEGRA_CEC_TX_REG_*`, `TEGRA_CEC_INT_STAT_*`.
- Integration role: hardware ABI used by `tegra_cec.c`.
- Study notes: TX words encode data plus EOM/broadcast/start/retry metadata; RX register exposes EOM/ACK side bits.
