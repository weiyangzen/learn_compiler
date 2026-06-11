# Research: sources/bpf-next/tools/testing/selftests/net/busy_poll_test.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/busy_poll_test.sh`
System-level busy-poll test using two linked `netdevsim` devices placed into separate namespaces. It configures a server/client path, then runs a `busy_poller` helper with tunables for busy-poll usecs/budget, suspend timeout, and NAPI threaded mode; file integrity is validated by comparing MD5 sums after `socat` transfer. Dependencies are `netdevsim`, sysfs device-link controls, `ethtool`, `socat`, the generated `busy_poller` binary, and root privileges. Risks are heavy environment dependence and coupling to netdevsim sysfs ABI, but it covers the end-to-end receive path that unit tests would miss.
