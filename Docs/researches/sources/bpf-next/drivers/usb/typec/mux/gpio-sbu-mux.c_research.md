# Research: sources/bpf-next/drivers/usb/typec/mux/gpio-sbu-mux.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/mux/gpio-sbu-mux.c`
- Purpose: generic GPIO-driven SBU mux/switch for systems with simple external enable/select lines.
- Important symbols/configuration: `gpio_sbu_switch_set()` tracks orientation-driven swapping and disable-on-none; `gpio_sbu_mux_set()` enables SBU routing only for DP-related states (`TYPEC_DP_STATE_C/D/E`), leaving USB/safe disabled.
- Dependencies/integration: platform driver, GPIO consumer API, Type-C switch/mux registration.
- Risks: mode handling is intentionally narrow; unsupported states are silently ignored. If `enable_gpio` is absent, mux operations return `-EOPNOTSUPP`.
- Study notes: this is a minimal hardware adapter, useful as a reference for non-I2C mux providers.
