# Research: sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.h

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.h`
- Purpose: protocol/state header for the wireless side of Gelic.
- Important symbols: LV1 wireless event codes, Eurus command IDs, packed config/result structs (`gelic_eurus_common_cfg`, `gelic_eurus_wep_cfg`, `gelic_eurus_wpa_cfg`, `gelic_eurus_scan_info`, `gelic_eurus_rssi_info`), and driver-local state enums for scan, cipher, WPA level, and association.
- Core state: `struct gelic_wl_info` owns scan cache, command/event workqueues, auth/cipher/PSK/WEP configuration, association state, and wireless statistics; `struct gelic_eurus_cmd` is the synchronous command wrapper.
- Dependencies: Linux Wireless Extensions types and the common Gelic card/port definitions from `ps3_gelic_net.h`.
- Integration role: this header defines the memory layout and state machine shared across wireless probe/open/interrupt/ioctl paths.
- Risks/study notes: most firmware-facing structs are packed and endian-sensitive; scan entries carry variable-length IE payloads; `wl_port()`/`port_wl()` depend on the private-data layout created in `gelic_wl_alloc()`, so that allocation shape is part of the implicit ABI.
