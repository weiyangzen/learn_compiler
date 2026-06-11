# Research: sources/bpf-next/tools/testing/selftests/uevent/uevent_filtering.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/uevent/uevent_filtering.c`
Purpose: tests whether kobject uevents are filtered by user/network namespace relationships. Important symbols: `uevent_listener()` creates a `NETLINK_KOBJECT_UEVENT` socket, optionally `unshare()`s `CLONE_NEWUSER`/`CLONE_NEWNET`, syncs with parent via `eventfd`, and filters received messages to `add@/devices/virtual/mem/full`; `do_test()` forks a child listener, triggers 10 uevents by writing `"add\n"` to `/sys/devices/virtual/mem/full/uevent`, then decides pass/fail based on child exit or timeout. Integration role: exercises kernel namespace ownership logic around uevent delivery. Risks/study notes: root-only, timing-based, and dependent on `full/uevent` existence; signal/timeouts are used to convert “no event” into success for negative cases.
