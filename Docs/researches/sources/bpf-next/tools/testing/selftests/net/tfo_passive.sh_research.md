# Research: sources/bpf-next/tools/testing/selftests/net/tfo_passive.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tfo_passive.sh`
Purpose: end-to-end passive TFO test using `netdevsim` devices linked across namespaces.

Important symbols/config:
- Creates two random netdevsim instances via sysfs (`new_device`), discovers their netdev names, moves them into `nssv` and `nscl`, assigns `SERVER_IP` / `CLIENT_IP`, and enables `net.ipv4.tcp_fastopen=519` on the server namespace.
- Uses namespace file descriptors plus per-netdev ifindexes to link the two netdevsim ports through `/sys/bus/netdevsim/link_device`.
- Runs `./tfo -s ...` under `timeout`, then `./tfo -c ...`, reads the server’s output file, and requires a nonzero NAPI ID.

Dependencies:
- `lib.sh` for `wait_local_port_listen`.
- `tfo` helper binary, `modprobe`, `udevadm`, sysfs access to `netdevsim`.

Integration role:
- Verifies that passive TFO connections on linked simulated NICs expose a valid incoming NAPI context.

Risks:
- Cleanup is mostly manual; there is no trap for all early-failure paths.
- Only one netdevsim device ID is explicitly deleted before unloading the module.
- Assumes `./tfo` is built in the current working directory.

Study notes:
- The test’s real target is not TFO data correctness, but socket metadata: accepted passive-TFO sockets should not report NAPI ID `0`.
