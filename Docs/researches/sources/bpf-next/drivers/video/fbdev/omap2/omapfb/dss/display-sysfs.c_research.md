# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display-sysfs.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display-sysfs.c`
Purpose: Sysfs control surface for registered DSS displays.

Important symbols/configuration: Per-display attributes include `name`, `display_name`, `enabled`, `tear_elim`, `timings`, `rotate`, `mirror`, and `wss`. `display_enabled_store()` toggles the panel via driver callbacks after checking connection state. `display_timings_store()` parses either `pal`/`ntsc` or a numeric timing tuple, validates via `check_timings`, then disables, retimes, and reenables the device. The file defines a custom `display_attribute`, `display_sysfs_ops`, and `display_ktype`.

Dependencies: Kobject/sysfs infrastructure, OMAP DSS device/driver callbacks, and optional VENC timing globals for PAL/NTSC parsing.

Integration role: Exposes a generic runtime control plane for all DSS displays, independent of panel-specific sysfs hooks. `display_init_sysfs()` walks all registered displays and creates a kobject per `dssdev->alias` under the DSS core device.

Risks: Attribute availability is callback-dependent; unsupported operations return `-ENOENT`. Timing changes force a disable/enable cycle. There is little policy here, so malformed user interaction can drive hardware reconfiguration directly if the underlying driver allows it.

Study notes: This file is the user-facing entry point into many driver operations. The show/store helpers are thin wrappers over `omap_dss_driver` methods.
