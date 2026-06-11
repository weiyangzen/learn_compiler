# Research: sources/bpf-next/drivers/input/misc/palmas-pwrbutton.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/palmas-pwrbutton.c`
- Purpose: Power-button driver for TI Palmas PMICs, reporting `KEY_POWER` and optionally configuring long-press shutdown duration and debounce from DT.
- Important symbols/config: `struct palmas_pwron`, delayed work `input_work` used to poll for release, `struct palmas_pwron_config`, and DT parsing in `palmas_pwron_params_ofinit()`.
- Dependencies: Palmas MFD accessors (`palmas_read`, `palmas_update_bits`), input core, threaded IRQ, delayed work, OF properties.
- Integration role: `probe()` parses optional DT timings, allocates state/input device, programs `PALMAS_LONG_PRESS_KEY` fields, requests the IRQ, registers the input device, and marks it wake-capable. IRQ reports press immediately and schedules delayed work that repeatedly reads line state until release.
- Risks: Manual allocation/free path, not devm-managed. Release detection depends on polling `PALMAS_INT1_LINE_STATE`, so unusual interrupt timing or line-state behavior could delay release reporting. DT timing values are rounded up to the nearest supported discrete setting.
- Study notes: Similar structure to the BBNSM driver: hardware gives a press interrupt, software polls until release. Long-press configuration is independent of Linux key reporting.
