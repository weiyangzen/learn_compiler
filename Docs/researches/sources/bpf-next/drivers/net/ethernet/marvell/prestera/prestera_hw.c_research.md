# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.c`
- Purpose: core firmware command/event transport layer above `prestera_device->send_req`, defining the wire protocol structs, command IDs, event parsing, and most hardware-facing switch/port/router/ACL/SPAN/counter/LAG/MDB operations.
- Important symbols/config: `enum prestera_cmd_type_t` enumerates firmware commands; dozens of packed message structs define request/response ABI; `prestera_hw_build_tests()` enforces struct sizes with `BUILD_BUG_ON`; `prestera_cmd_ret()` / `prestera_cmd()` centralize request/ACK handling; event parser table `fw_event_parsers[]` currently handles port and FDB events.
- Dependencies: almost every higher-level Prestera subsystem depends on this file; includes ACL/counter/router headers and core Linux networking helpers.
- Integration role: this is the driver’s firmware ABI boundary. Higher layers call small wrappers like `prestera_hw_port_phy_mode_set()`, `prestera_hw_vtcam_rule_add()`, `prestera_hw_counter_*()`, `prestera_hw_rif_create()`, etc., while switch init installs event and packet receive callbacks into `struct prestera_device`.
- Risks: ABI coupling is extremely strict; any struct layout drift breaks firmware compatibility. Many request structs rely on zero-initialization or implicit padding. Event handler registration uses one handler per type and ignores the `fn` parameter on unregister lookup. Some functions use static buffers (`prestera_hw_nhgrp_blk_get()` response), which are not obviously concurrency-safe.
- Study notes: size assertions are high-value reading because they reveal exact firmware message contracts. Endianness handling is consistent and pervasive. This file also exposes the supported hardware concepts: vTCAM ACL, flood domains/MDB, policers, router RIF/VR/LPM/NH, CPU-code counters.
