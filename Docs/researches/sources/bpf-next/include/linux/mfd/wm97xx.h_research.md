# Research: sources/bpf-next/include/linux/mfd/wm97xx.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mfd/wm97xx.h`
Purpose: tiny platform-data header for WM97xx MFD clients. It exposes the bundle a child driver needs from the parent/core.

Important symbols: `struct wm97xx_platform_data` carries `ac97`, `regmap`, and optional `batt_pdata`. All other types are forward-declared, so this header is intentionally dependency-light.

Dependencies/integration: ties MFD child devices to ALSA AC97 (`struct snd_ac97`), register access (`struct regmap`), and battery-specific pdata. Consumers must include fuller type definitions elsewhere before dereferencing.

Risks: this is an ABI-like struct between kernel subsystems; field order/name changes will break out-of-tree users and platform glue. Ownership/lifetime rules are not encoded here, so callers must ensure the pointed objects outlive users.

Study notes: useful as a pattern for Linux platform-data headers that avoid include bloat through forward declarations.
