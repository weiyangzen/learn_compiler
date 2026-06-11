# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.h

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.h`
- Purpose: minimal header for sysfs lifecycle hooks.
- Important symbols/configuration: declares `wlcore_sysfs_init()` and `wlcore_sysfs_free()`.
- Dependencies: relies on `struct wl1271` being visible to includers through prior headers.
- Integration role: lets core bring-up/teardown register and unregister the sysfs surface.
- Risks: none beyond ordinary init/free pairing.
- Study notes: purely an interface header; all behavior is in `sysfs.c`.
