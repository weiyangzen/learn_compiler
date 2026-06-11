# Research: sources/bpf-next/drivers/thermal/gov_user_space.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/gov_user_space.c`
- Purpose: governor that does not throttle directly; it emits userspace notifications on trip crossings.
- Key symbols: `user_space_trip_crossed()` builds `NAME/TEMP/TRIP/EVENT` uevent env strings and sends `KOBJ_CHANGE`; `user_space_bind()` prints a one-time recommendation for netlink.
- Dependencies/integration: thermal governor hooks `.trip_crossed` and `.bind_to_tz`; notification path is plain kobject uevents.
- Risks/study notes: four `kasprintf()` allocations are unchecked before `kobject_uevent_env()`; no mitigation logic exists, so policy is entirely external.
