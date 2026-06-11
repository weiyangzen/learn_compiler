# Research: sources/bpf-next/net/6lowpan/debugfs.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/debugfs.c`
- Purpose: debugfs interface for per-device IPHC context tables and IEEE 802.15.4 state. Exposes context flags (`active`, `compression`), prefix/prefix length, a tabular `show` view, and `short_addr` for 802.15.4 devices.
- Integration: operates on `lowpan_dev(dev)->ctx`, using `spin_lock_bh()` around context table reads/writes; `lowpan_dev_debugfs_init()` creates one directory per netdevice and one subdirectory per context ID.
- Risks/study notes: prefix writes parse text with fixed-format `sscanf()` into eight 16-bit chunks; debugfs permissions gate mutability but there is no additional policy layer here; root-level init/exit are global and device init/exit are per-netdevice.
