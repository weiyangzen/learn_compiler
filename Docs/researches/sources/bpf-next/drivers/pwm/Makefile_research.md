# Research: sources/bpf-next/drivers/pwm/Makefile

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/Makefile`
- Purpose: build map from `CONFIG_PWM*` symbols to object files for the PWM subsystem.
- Important symbols: `obj-$(CONFIG_PWM) += core.o` makes the subsystem core unconditional once PWM is enabled; each visible driver has a matching object line, including split drivers like `pwm-dwc-core.o` and `pwm-dwc.o`.
- Dependencies/integration: reflects the Kconfig surface exactly; `CONFIG_PWM_LPSS` builds shared code plus bus-specific frontends; `CONFIG_PWM_TH1520` maps to Rust-produced `pwm_th1520.o`.
- Risks: build/link expectations depend on symbol consistency with Kconfig; mismatches here would silently drop drivers.
- Study notes: use this alongside Kconfig to understand which files are standalone drivers versus shared support code.
