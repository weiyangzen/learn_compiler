# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-netdev.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-netdev.c`
- Purpose: Rich network-device trigger that can reflect link state, duplex, link speed, TX/RX activity, and optionally offload control to LED hardware.
- Important symbols/config: `struct led_netdev_data`; sysfs attributes `device_name`, `interval`, `offloaded`, and mode bits (`link`, `rx`, `tx`, `link_1000`, etc.); helpers `can_hw_control()` and `set_baseline_state()`.
- Dependencies/integration: uses netdevice notifiers, ethtool link settings, delayed work polling of stats, and optional LED hardware-control callbacks.
- Risks/study notes: lock ordering is nontrivial (`rtnl_lock()` before trigger mutex in `set_device_name()`); unsupported hw-offload modes intentionally fall back to software or return `-EOPNOTSUPP` depending on LED capabilities.
