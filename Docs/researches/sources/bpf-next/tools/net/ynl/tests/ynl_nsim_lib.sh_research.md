# Research: sources/bpf-next/tools/net/ynl/tests/ynl_nsim_lib.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/ynl_nsim_lib.sh`
- Purpose: shared shell helper to create/delete a netdevsim device and configure basic IPv4/IPv6 addresses.
- Important symbols/config: `NSIM_ID=1337`, `nsim_setup()`, `nsim_cleanup()`, `trap`, `KSFT_SKIP=4`.
- Dependencies: `modprobe`, `/sys/bus/netdevsim/*`, `udevadm`, `ip`.
- Integration role: common environment bootstrap for multiple YNL shell wrappers.
- Risks/study notes: hard-coded device ID/name can collide with concurrent runs; assumes root privileges and kernel netdevsim support. Errors in device rename or address add abort the whole wrapped test.
