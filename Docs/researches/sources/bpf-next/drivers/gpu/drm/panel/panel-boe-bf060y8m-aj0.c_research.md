# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-bf060y8m-aj0.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-bf060y8m-aj0.c`
- Purpose: MIPI DSI OLED panel driver for BOE BF060Y8M-AJ0 on SW43404, with multiple supply rails and DCS backlight.
- Important symbols: five-supply enum and bulk array, `boe_bf060y8m_aj0_on()/off()` command sequences, voltage/current validation in `boe_bf060y8m_aj0_init_vregs()`, nonlinear backlight properties.
- Dependencies: MIPI DSI, regulator bulk APIs, reset GPIO, backlight class, DRM panel core.
- Integration role: models a more demanding phone OLED power sequence with explicit ELVDD/ELVSS handling, supported-voltage checks, and brightness control through DCS.
- Risks: voltage-support checks use `regulator_is_supported_voltage()` and return raw failures, so fixed regulators or incomplete regulator ops could affect probe behavior; `EL_VSS` validation treats a negative rail as a positive magnitude range, which is intentional but worth noticing.
- Study notes: `panel.prepare_prev_first = true` signals ordering requirements relative to attached bridge/host behavior.
