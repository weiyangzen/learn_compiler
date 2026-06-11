# Research: sources/bpf-next/drivers/platform/chrome/cros_kbd_led_backlight.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_kbd_led_backlight.c`
- Purpose: keyboard backlight LED driver supporting two backends: ACPI methods and Chrome EC PWM commands via MFD child devices.
- Important symbols: `keyboard_led_drvdata` abstracts backend ops; ACPI backend uses `\_SB.KBLT.KBQC`/`.KBCM`; EC backend uses `EC_CMD_PWM_SET/GET_KEYBOARD_BACKLIGHT`; common probe registers LED class device `chromeos::kbd_backlight`.
- Dependencies/config: ACPI path under `CONFIG_ACPI`; EC path under `CONFIG_MFD_CROS_EC_DEV`; uses LED subsystem and optional MFD cell detection.
- Integration role: unifies legacy firmware-controlled backlight and EC-backed PWM control behind one LED classdev; probe chooses MFD-vs-match-data backend dynamically.
- Risks: ACPI getter returns `-EIO` cast as `enum led_brightness`; duplicate registration is mapped from `-EEXIST` to `-ENODEV`; backend selection depends on parentage and match data.
- Study notes: the core design is “policy-free dispatch table plus one LED registration”; follow `keyboard_led_is_mfd_device()` to see how the EC path is preferred.
