# Research: sources/bpf-next/drivers/net/wireguard/main.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/main.c`
Purpose: module init/exit ordering for WireGuard. Important flow: slab init/selftests under `DEBUG`, `wg_noise_init()`, peer/device/genetlink init, then reverse-order teardown.
Dependencies/integration: top-level loader tying together allowedips, peer management, device registration, and genetlink family registration. Risks/study notes: init ordering is intentional because later subsystems depend on earlier allocators and global state; debug selftests can hard-fail module load.
