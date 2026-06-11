# Research: sources/bpf-next/drivers/thunderbolt/lc.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/lc.c`
- Purpose: support for the Thunderbolt link controller (LC): port reset, port/XDomain configuration hints, sleep/wake configuration, xHCI routing, DP sink allocation, and force-power.
- Important symbols/config:
  - `tb_lc_read_uuid()` reads UUID fuse registers from LC capability.
  - `find_port_lc_cap()` derives per-port LC register window from the LC descriptor.
  - Port/link state operations: `tb_lc_reset_port()`, `tb_lc_configure_port()`, `tb_lc_unconfigure_port()`, `tb_lc_start_lane_initialization()`.
  - XDomain marking: `tb_lc_configure_xdomain()` / `tb_lc_unconfigure_xdomain()`.
  - Gen3-only helpers: USB plugged status, xHCI connect/disconnect, DP sink query/alloc/dealloc.
  - Power management hooks: `tb_lc_set_wake()`, `tb_lc_set_sleep()`, `tb_lc_force_power()`.
- Dependencies: switch/port config-space read/write helpers and LC register definitions from `tb.h`/related headers.
- Integration role: hardware-side state programming layer used by topology, PM, DP tunneling, and auth flows where LC state must reflect software routing decisions.
- Risks:
  - Many helpers silently no-op or return false on older generations; callers need to understand generation gating.
  - Sink allocation semantics are generation- and ownership-sensitive (`TB_LC_SNK_ALLOCATION_*`), so mismatched CM/firmware ownership could cause resource conflicts.
  - `tb_lc_unconfigure_*()` wrappers ignore return values from the underlying write helper.
- Study notes: map these helpers to switch generation rules; this file is mostly “policy translated into register bits”.
