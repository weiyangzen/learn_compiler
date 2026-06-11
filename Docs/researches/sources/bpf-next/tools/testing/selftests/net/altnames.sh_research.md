# Research: sources/bpf-next/tools/testing/selftests/net/altnames.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/altnames.sh`
Shell test for interface alternative names via `ip link property ... altname`. It creates a dummy device, adds short and long altnames, verifies `ip -j -p link show` JSON fields with `jq`, deletes one altname, and confirms lookup failure. Dependencies are `iproute2`, `jq`, and `forwarding/lib.sh`; integration focus is rtnetlink/iproute2 exposure of altname metadata.
