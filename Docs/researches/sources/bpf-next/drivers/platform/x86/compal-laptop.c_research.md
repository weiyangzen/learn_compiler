# Research: sources/bpf-next/drivers/platform/x86/compal-laptop.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/compal-laptop.c`
- Purpose: platform/x86 driver for Compal laptops, exposing EC-backed backlight, rfkill, wake-up toggles, hwmon fan/temp data, and battery/power-supply properties.
- Important symbols:
  - `struct compal_data` holds fan-control state and cached battery identity strings.
  - EC helpers `ec_read_u8/u16/s16`, `ec_read_sequence`, plus feature-specific helpers like `set_backlight_level()`, `set_pwm()`, `get_fan_rpm()`.
  - `pwm_lookup_table[256]` is a hand-tuned nonlinear mapping from logical PWM to EC command bytes.
  - DMI table gates support; `extra_features` enables wake/hwmon/power_supply only for selected boards.
- Dependencies/config: ACPI must be enabled; depends on EC accessors, DMI matching, backlight/rfkill/hwmon/power_supply subsystems, and `acpi_video_get_backlight_type()`.
- Integration role:
  - Module init optionally registers a vendor backlight device, platform driver/device pair, then rfkill devices.
  - `compal_probe()` attaches sysfs groups, hwmon device, and a battery `power_supply` when `extra_features` is set.
  - Userspace sees `/sys/devices/platform/compal-laptop/`, `/sys/class/backlight/compal-laptop/`, `/sys/class/rfkill/`, `/sys/class/hwmon/`, and `/sys/class/power_supply/`.
- Risks:
  - EC register map is model-specific; `force=1` can drive unsupported hardware.
  - `bat_is_present()` reads `BAT_STATUS2` but checks `BAT_S1_EXISTS`, a cross-register naming mismatch worth verifying.
  - Several interpretations are explicitly heuristic (`BAT_TEMP`, manufacturer/model strings, PWM linearity).
  - `pwm_enable_store()` accepts any nonnegative value; values other than `0`/`1` all mean “motherboard control”.
- Study notes: the file is a good example of an older EC-centric laptop driver that manually binds multiple Linux subsystems around a small set of firmware registers.
