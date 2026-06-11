# Research: sources/bpf-next/drivers/thunderbolt/tmu.c

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tmu.c`
- Purpose: implements Thunderbolt Time Management Unit mode detection, configuration, enable/disable flows, and USB4 local-time posting.
- Important symbols: `tmu_rates[]`, `tmu_params[]`, `tb_switch_tmu_init()`, `tb_switch_tmu_post_time()`, `tb_switch_tmu_disable()`, `tb_switch_tmu_enable()`, `tb_switch_tmu_configure()`, plus many helpers for per-switch/per-port register programming.
- Configuration logic: TMU modes include off, low-res uni, HiFi uni, HiFi bi, and enhanced MedRes uni. Mode support is inferred from router version and `UCAP`/enhanced capability bits. Register programming uses offsets/masks from `tb_regs.h`.
- Dependencies: `linux/delay.h`, `"tb.h"`, and low-level helpers like `tb_sw_read/write`, `tb_port_read/write`, topology helpers (`tb_upstream_port`, `tb_switch_parent`, `tb_switch_is_usb4`, `usb4_switch_version`), and logging macros.
- Integration role: policy/mechanism layer for time synchronization between routers. It ties hardware register sequences to topology-aware state transitions and exposes the main control entry points other Thunderbolt code would call.
- Risks: state transitions are subtle and split across off/enable/change/rollback paths; some error recovery intentionally ignores failures; several operations depend on upstream/downstream directionality being correct. `tb_port_tmu_time_sync_disable()` passing `true` into `tb_port_tmu_time_sync()` is counterintuitive and worth tracing carefully.
- Study notes: read this as a state machine. The key distinction is initial enable from `OFF` versus mode change among already-enabled legacy modes, with enhanced uni-directional mode handled separately.
