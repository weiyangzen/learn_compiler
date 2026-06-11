# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mcu_mpc8349emitx.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mcu_mpc8349emitx.c`
Purpose: I2C driver for an mITX-compatible MCU that provides soft power-off, a button status poller, and a tiny 2-line GPIO expander. Important symbols: `struct mcu`, control-register bit definitions, shutdown polling thread `shutdown_thread_fn()`, sysfs `status` attribute, `mcu_power_off()`, gpiochip methods, and probe/remove paths. Dependencies include I2C SMBus, gpiolib, kthreads, and global `pm_power_off`. Integration role: once probed, it may claim system power-off service and exposes MCU-controlled GPIOs to the kernel. Risks/study notes: global singleton state (`glob_mcu`, `shutdown_thread`) makes multi-device scenarios unsafe; button handling is polling-based and there is a noted race around installing `pm_power_off`.
