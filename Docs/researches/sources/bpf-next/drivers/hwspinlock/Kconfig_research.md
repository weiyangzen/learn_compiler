# Research: sources/bpf-next/drivers/hwspinlock/Kconfig

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/Kconfig`
Top-level Kconfig menu for the hardware spinlock framework and its SoC drivers. `HWSPINLOCK` gates the subsystem, and per-vendor options (`OMAP`, `QCOM`, `SPRD`, `STM32`, `SUN6I`) carry architecture/`COMPILE_TEST` constraints plus a `MFD_SYSCON` select for Qualcomm. Integration role is purely build-time feature selection. Study note: there is no option for the core object itself beyond `CONFIG_HWSPINLOCK`; enabling the menu pulls in framework code and vendor drivers through `Makefile`.
