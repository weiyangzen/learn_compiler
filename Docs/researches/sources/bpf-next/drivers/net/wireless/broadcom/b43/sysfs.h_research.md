# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.h`
- Purpose: declaration header for sysfs registration lifecycle.
- Important symbols: `b43_sysfs_register()` and `b43_sysfs_unregister()`.
- Dependencies: only a forward declaration of `struct b43_wldev`.
- Integration role: lets core bring-up/teardown code add or remove the interference sysfs attribute without depending on implementation details.
- Risks: none in the header.
- Study notes: the interface is intentionally tiny because only one attribute is implemented here.
