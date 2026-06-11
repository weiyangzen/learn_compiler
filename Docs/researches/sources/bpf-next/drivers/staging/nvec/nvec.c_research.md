# Research: sources/bpf-next/drivers/staging/nvec/nvec.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec.c`
- Purpose: NVEC core driver implementing Tegra I2C-slave-side transport, message pooling, sync/async command APIs, notifier fanout, suspend/power-off hooks, and MFD child registration.
- Key symbols: `nvec_msg_alloc()/free()`, `nvec_write_async()/sync()`, `nvec_request_master()`, `nvec_dispatch()`, `nvec_interrupt()`, `tegra_init_i2c_slave()`, `tegra_nvec_probe()`. `nvec_devices[]` defines child platform devices.
- Dependencies/integration: depends on Tegra clock/reset/MMIO/GPIO/IRQ APIs, MFD core, and notifier chains. Child drivers consume exported notifier and write APIs from `nvec.h`.
- Risks: transport is an interrupt-driven state machine over slave I2C register bits; sync completion matches only the first two request bytes (`sync_write_pending`), so protocol uniqueness matters; comments document core quirks/workarounds (battery incomplete RX, global event toggling, `pm_power_off` ownership FIXME).
- Study notes: outgoing TX reserves only upper 75% of the message pool to keep RX capacity available; unhandled control events fall through to `nvec_status_notifier()` for diagnostics; probe enables global EC events, unmutes speakers, and enables lid/power-button event masks.
