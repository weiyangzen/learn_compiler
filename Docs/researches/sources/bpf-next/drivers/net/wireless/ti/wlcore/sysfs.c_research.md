# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.c`
- Purpose: sysfs surface for Bluetooth coexistence toggling, hardware PG version reporting, and host-side firmware log extraction.
- Important symbols/configuration: `bt_coex_state` reads/writes `wl->sg_enabled`; `hw_pg_ver` exposes `wl->hw_pg_ver`; binary attr `fwlog` drains `wl->fwlog` and compacts the remaining bytes in place.
- Dependencies: runtime PM for applying coexistence changes to live firmware, ACX SG enable command, and `wl->mutex` for serialization.
- Integration role: initialized from core bring-up after hardware registration and freed during teardown.
- Risks: `fwlog` is destructive-read only; consumers cannot seek and old log bytes are discarded after read. `bt_coex_state_store()` treats parse failures as non-fatal from userspace perspective and still returns `count`.
- Study notes: `wlcore_free_hw()` sets `wl->fwlog_size = -1` under mutex to unblock/terminate readers cleanly.
