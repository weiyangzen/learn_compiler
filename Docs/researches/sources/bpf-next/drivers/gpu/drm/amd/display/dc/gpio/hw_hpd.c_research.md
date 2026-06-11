# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.c`
- Purpose: specializes generic GPIO support for HPD pins, including interrupt-mode reads and HPD debounce/delay configuration.
- Important symbols: `dal_hw_hpd_get_value` returns `DC_HPD_SENSE_DELAYED` when mode is `GPIO_MODE_INTERRUPT`; `dal_hw_hpd_set_config` writes connect/disconnect delay fields from `gpio_config_data`; `funcs` wires HPD into the common GPIO interface.
- Dependencies: uses `hw_gpio` base helpers, HPD-specific register metadata from `hpd_regs.h`, and allocation/helpers from `dm_services.h`.
- Integration role: `dal_hw_hpd_init` allocates and constructs an HPD pin object; `dal_hw_hpd_get_pin` exposes the embedded `hw_gpio_pin` to generic GPIO consumers.
- Risks/study notes: `dal_hw_hpd_init` checks `en > GPIO_DDC_LINE_MAX`, which is slightly surprising for HPD and worth verifying against shared numbering; config delay values are divided by 10 before programming, so caller units matter.
