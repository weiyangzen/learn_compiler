# Research: sources/bpf-next/drivers/hwmon/gpd-fan.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gpd-fan.c`
Purpose: platform hwmon driver for several GPD handheld/laptop models whose embedded controller exposes fan RPM and PWM via raw I/O ports.

Important symbols/configuration: global singleton `gpd_driver_priv` stores active board description, cached PWM mode, and last written PWM; per-model `gpd_fan_drvdata` tables define EC ports, offsets, and PWM scaling; DMI table and module parameter `gpd_fan_board` choose the board; `gpd_ecram_read/write()` implement the EC indirect addressing protocol; PWM enable state uses custom enum values `DISABLE`, `MANUAL`, `AUTOMATIC`.

Dependencies/integration: integrates as a synthetic `platform_create_bundle()` device/driver pair after DMI or module-param matching, then registers hwmon via `devm_hwmon_device_register_with_info()`. It directly uses x86 port I/O (`inb/outb`) and requests the I/O range via platform resources.

Risks: driver state is global, so it is inherently single-device and not reentrant. There is no explicit locking around read/write paths or cached `pwm_enable`/`pwm_value`. Range checks use `in_range(val, 0, 256)`, which visibly allows `256` even though comments and hwmon PWM semantics expect `0..255`.

Study notes: board-specific behavior is largely split into read/write helpers and `*_set_pwm_enable()` variants. `win4` also has a one-off EC initialization workaround in `gpd_win4_init_ec()`.
