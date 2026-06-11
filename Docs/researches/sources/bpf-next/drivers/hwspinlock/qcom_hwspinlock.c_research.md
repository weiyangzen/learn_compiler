# Research: sources/bpf-next/drivers/hwspinlock/qcom_hwspinlock.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/qcom_hwspinlock.c`
Qualcomm backend implemented over `regmap_field`, supporting either a referenced syscon layout or direct MMIO-regmap setup depending on DT. Key pieces are `qcom_hwspinlock_trylock()`/`unlock()`/`bust()`, the SoC-specific `regmap_config` + offset/stride match data, and dual probe helpers for syscon vs MMIO discovery. It depends on DT, regmap, MFD syscon, and the generic core. Main risk is contract mismatch: `qcom_hwspinlock_trylock()` returns negative regmap errors, but the hwspinlock core treats any nonzero value as success, so bus/register failures can be misinterpreted as a lock acquisition.
