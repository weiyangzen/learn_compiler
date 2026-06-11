# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib_notifications.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib_notifications.sh`
- Purpose: validates route notification counts and flags (`rt_trap`, `rt_offload_failed`) for add/delete/replace/offload-failed cases in IPv4 and IPv6.
- Important symbols/config: monitors `ip monitor route` output into temp files; varies `fib_notify_on_flag_change` between 0/1/2.
- Integration role: checks userspace netlink notifications, not just route programming success, after operations against a netdevsim-backed namespace.
- Dependencies: `lib.sh`, `ip`, `devlink`, debugfs.
- Risks: string matching on `ip monitor` output is tool-format sensitive; uses sleeps and background monitor kill timing.
- Study notes: good reference for the meaning of `fib_notify_on_flag_change=2`: emit extra notifications only for offload-failed transitions.
