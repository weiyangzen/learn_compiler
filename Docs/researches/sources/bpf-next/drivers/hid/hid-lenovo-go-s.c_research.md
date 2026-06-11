# Research: sources/bpf-next/drivers/hid/hid-lenovo-go-s.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-lenovo-go-s.c`
- Purpose: configuration-side HID driver for Lenovo Legion Go S devices, exposing MCU/gamepad/touchpad/RGB settings through sysfs and a multicolor LED class device.
- Important symbols: global static `drvdata` (`struct hid_gos_cfg`); 64-byte `command_report`/`version_report`; `hid_gos_raw_event()` decodes incoming configuration-interface packets; `mcu_property_out()` serializes output reports and waits on `send_cmd_complete`; many sysfs helpers/macros generate attribute handlers; `gos_cdev_rgb` plus RGB sysfs group expose joystick-ring lighting.
- Dependencies: USB endpoint discrimination (`GO_S_CFG_INTF_IN`), HID raw/output report channel, completions, delayed work, multicolor LED subsystem, sysfs groups.
- Integration role: only the configuration interface is handled specially; other interfaces are started as generic HID devices. The driver builds a user-facing control plane on top of proprietary MCU commands.
- Risks: `drvdata` is file-global, so the implementation is effectively single-device; `mcu_property_out()` ignores timeout/error results after waiting and always returns `0`; several setters send zero-length payloads when value `0` is chosen, which is protocol-specific and fragile; endpoint detection assumes `cur_altsetting->endpoint` indexing is enough.
- Study notes: startup queries are deferred because immediate probe-time commands reportedly lock the MCU; RGB profile indexing uses `drvdata.rgb_profile + 2`, so profile numbering is protocol-coupled.
