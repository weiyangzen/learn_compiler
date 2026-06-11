# Research: sources/bpf-next/drivers/mfd/cros_ec_dev.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/cros_ec_dev.c`
- Purpose: ChromeOS EC platform driver that discovers EC capabilities and hotplugs a variable set of child devices plus a userspace-visible class device.
- Important symbols: `struct class cros_class`, feature-to-name and feature-to-cells tables, `ec_device_probe()`, hotplugged child arrays for sensor hub, GPIO, RTC, UCSI, charger, LEDs, PCHG, platform tools, VBC, etc.
- Dependencies/config: parent provides `struct cros_ec_platform` and underlying EC transport/protocol state; uses EC feature commands, optional DMI quirk for Lightbar, OF property `google,has-vbc-nvram`.
- Integration role: allocates `struct cros_ec_dev`, creates `/sys/class/chromeos/<ec_name>` device, probes EC features and other commands, and dynamically adds only the subdevices supported by the firmware/platform.
- Risks: many child-add failures are logged but not fatal, so platform functionality can degrade partially; feature detection is command-based and therefore probe-time dependent on EC responsiveness.
- Study notes: this is more dynamic than typical MFDs: children are runtime capability-driven rather than fixed by compatible string alone.
