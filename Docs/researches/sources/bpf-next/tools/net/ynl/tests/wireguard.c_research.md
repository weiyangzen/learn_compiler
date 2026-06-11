# Research: sources/bpf-next/tools/net/ynl/tests/wireguard.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/wireguard.c`
- Purpose: standalone demo/test program dumping WireGuard device info and peers.
- Important symbols: `build_request()` chooses `ifindex` vs `ifname`, `print_peer_header()`, `print_allowed_ip()`, `wireguard_get_device_dump()`.
- Dependencies: `ynl.h`, generated `wireguard-user.h`, inet helpers.
- Integration role: example consumer of generated dump APIs for nested multi-value peer/allowed-IP structures.
- Risks/study notes: no kselftest harness or setup; expects a real WireGuard-capable environment. `errno` is read after `strtol()` without resetting to `0`, so prior `errno` state could misclassify numeric parsing.
