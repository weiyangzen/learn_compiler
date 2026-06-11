# Research: sources/bpf-next/drivers/thunderbolt/tunnel.h

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tunnel.h`
- Purpose: public interface and data model for Thunderbolt tunnels.
- Important symbols: `enum tb_tunnel_type`, `enum tb_tunnel_state`, `struct tb_tunnel`, discovery/allocation APIs, lifecycle APIs, bandwidth APIs, event enum `tb_tunnel_event`, and logging helpers `tb_tunnel_*`.
- Configuration/model details: `struct tb_tunnel` embeds type-specific hook pointers for activation, bandwidth calculation/allocation, teardown, and async DPRX callback state. `paths[]` is a flex-array annotated with `__counted_by(npaths)`.
- Dependencies: `"tb.h"` for core Thunderbolt types, Linux `kref`, workqueue, and list infrastructure through included definitions.
- Integration role: abstraction boundary between generic tunnel management and transport-specific implementations in `tunnel.c`. Callers operate mostly through this API and the function-pointer hooks hidden behind the struct.
- Risks: the struct mixes common state, async DP-specific state, and function hooks; misuse of state (`INACTIVE` vs `ACTIVATING` vs `ACTIVE`) can lead to wrong bandwidth semantics. Logging macros assume both endpoint ports are non-NULL and dereference them.
- Study notes: read this before `tunnel.c` to understand the contract: alloc/discover build the object, activate/deactivate drive hooks, and the bandwidth helpers are optional capabilities rather than guaranteed features.
