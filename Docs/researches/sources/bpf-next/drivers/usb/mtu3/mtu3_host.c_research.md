# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_host.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_host.c`
- Purpose: host-side glue for MTU3/xHCI integration, port power/mode control, wakeup register programming, and child-platform-device creation.
- Important symbols: wakeup register/version constants, `ssusb_wakeup_of_property_parse`, `ssusb_wakeup_set`, `ssusb_host_enable/disable`, `ssusb_host_suspend/resume`, and `ssusb_host_init/exit`.
- Dependencies/integration: manipulates IPPC registers, uses syscon/regmap for SoC-specific wakeup glue, populates child devices with `of_platform_populate`, and coordinates VBUS with OTG state.
- Risks/study notes: wakeup handling is highly SoC-version-specific; port masks can disable selected U2/U3 ports; host setup assumes port0 is the OTG-capable port and powers VBUS accordingly; suspend/resume paths may skip port0 depending on current DRD role.
