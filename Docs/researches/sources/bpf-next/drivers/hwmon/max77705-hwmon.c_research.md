# Research: sources/bpf-next/drivers/hwmon/max77705-hwmon.c

Source group: `group-001890-5bd1d7a72252`
Grouped report: `Docs/researches/groups/group-001890-5bd1d7a72252_research.md`

## `sources/bpf-next/drivers/hwmon/max77705-hwmon.c`
Purpose: minimal platform hwmon front-end for MAX77705 PMIC current/voltage telemetry, reusing the parent MFD regmap. The main abstraction is `struct channel_desc`, with separate current/voltage descriptor tables and `max77705_read_and_convert()` converting raw register values into hwmon units using per-register nano-scale resolutions and optional sign extension. Integration is via `dev_get_regmap(pdev->dev.parent, NULL)` and `devm_hwmon_device_register_with_info()`; it depends on register constants from `linux/mfd/max77705-private.h`. Risks/study notes: the driver exposes only read-only instantaneous values plus one current average; labels are register-name strings, not user-friendly rails; `hwmon_curr` visibility/read-string uses `hwmon_in_label` tokens, which is consistent with hwmon label attrs but worth verifying against conventions.
