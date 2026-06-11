# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_basic.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_basic.sh`
- Purpose: smoke test for dynamic netconsole target delivery across both basic/extended formats and IPv4/IPv6.
- Important symbols/config: loops over `FORMAT in {basic,extended}` and `IP_VERSION in {ipv6,ipv4}`, writes printk levels, uses `/tmp/${TARGET}` as receive file.
- Integration role: sets up namespace/interfaces through `lib_netcons.sh`, configures a target, optionally adds userdata, listens with `socat`, writes to `/dev/kmsg`, and validates received payload formatting.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`, `socat`, configfs/dynamic netconsole support.
- Risks: reuses a fixed output path; relies on busywait timing and kernel log routing; test explicitly pollutes `/dev/kmsg`.
- Study notes: this is the simplest end-to-end netconsole path and establishes the library workflow used by later tests.
