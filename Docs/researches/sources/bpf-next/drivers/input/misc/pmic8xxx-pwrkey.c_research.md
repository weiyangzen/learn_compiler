# Research: sources/bpf-next/drivers/input/misc/pmic8xxx-pwrkey.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/pmic8xxx-pwrkey.c`
Qualcomm PMIC power-key platform driver: exposes `KEY_POWER`, programs debounce / pull-up in `PON_CNTL_1`, and installs separate press/release IRQ handlers. Important symbols are `struct pmic8xxx_pwrkey`, `pmic8xxx_pwrkey_probe()`, generic shutdown hook `pmic8xxx_pwrkey_shutdown()`, and PM8058/PM8921-specific helpers that toggle SMPL and regulator/pulldown state through `regmap`. Dependencies are the input core, OF properties (`debounce`, `pull-up`), parent `regmap`, and PM sleep wakeup handling. Integration-wise this is both an input driver and a shutdown-policy helper for matched PMICs; the PM8058 path contains the most hardware-specific sequencing and silently ignores several helper return values during shutdown, which is a notable robustness risk when analyzing power-off behavior.
