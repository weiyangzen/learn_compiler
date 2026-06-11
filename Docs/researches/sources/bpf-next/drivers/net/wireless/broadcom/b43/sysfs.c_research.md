# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.c`
- Purpose: exposes a writable sysfs knob for interference mitigation mode on G-PHY devices.
- Important symbols/configuration: `get_integer()` parses up to 10 decimal characters with `simple_strtol`; `DEVICE_ATTR(interference, 0644, ...)` defines the sysfs file; accepted user values map `0..3` to `B43_INTERFMODE_*`.
- Dependencies: Linux capability checks (`CAP_NET_ADMIN`), sysfs helpers (`sysfs_emit`, `device_create_file`), `b43.h`, `main.h`, `phy_common.h`; uses `wldev->phy.ops->interf_mitigation`.
- Integration role: `b43_sysfs_register()` installs the attribute once the device is initialized; show/store lock `wl->mutex`, verify permissions, gate on PHY type or callback presence, and hand actual mitigation changes to the PHY ops implementation.
- Risks: show path only supports `B43_PHYTYPE_G`; store path does not enforce G-PHY explicitly and instead relies on the ops callback. `simple_strtol` is legacy parsing and accepts prefixes/partial content more loosely than stricter helpers. The hardcoded text/number ABI is user-visible and must remain stable once exposed.
- Study notes: this is a thin policy surface over PHY ops. The mode numbers are the real interface; the descriptive strings are just for humans. `B43_INTERFMODE_AUTOWLAN` is accepted on write but not rendered explicitly on read, which is a small asymmetry to remember.
