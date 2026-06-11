# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/peer.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/peer.sh`
- Purpose: tests netdevsim peer-linking between two devices across namespaces, including argument validation, carrier behavior, and actual packet delivery.
- Important symbols/config: uses sysfs control files `new_device`, `del_device`, `link_device`, `unlink_device`; stores namespace FDs and ifindexes to build link commands.
- Integration role: validates both control-plane linking/unlinking and data-plane connectivity via `socat` TCP transfer.
- Dependencies: `lib.sh`, `netdevsim`, `ip netns`, `socat`, `udevadm`.
- Risks: manual shell error handling rather than shared kselftest helpers; temp file and background `socat` cleanup are ad hoc.
- Study notes: unlike many scripts here, this one is mostly standalone and exercises a very specific netdevsim sysfs API.
