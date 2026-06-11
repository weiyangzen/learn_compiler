# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.c

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.c`
- Purpose: implements SPAN/mirroring session management, destination resolution/offload, trigger binding, analyzer port tracking, and ASIC-generation-specific behavior for Spectrum.
- Important symbols: `struct mlxsw_sp_span` owns all SPAN entries, analyzed-port refs, trigger entries, and policer-base state; `mlxsw_sp_span_entry_ops` instances handle CPU, physical port, GRE TAP v4/v6, VLAN, and NOP backends; `mlxsw_sp_span_trigger_ops` handles per-port vs global triggers.
- Dependencies: kernel bridge/VLAN/LAG/neigh/tunnel APIs; `spectrum_ipip.h`, `spectrum_span.h`, `spectrum_switchdev.h`; hardware programming via `MLXSW_REG(mpat/mpar/mpagr/momte/mogcr)` register pack/write/query helpers.
- Integration role: allocates mirror “agents” (`mlxsw_sp_span_agent_get/put`), binds them to triggers (`mlxsw_sp_span_agent_bind/unbind`), and reacts to topology/FDB/bridge changes through `mlxsw_sp_span_respin()`. `spectrum_switchdev.c` explicitly schedules respins after bridge/FDB events.
- Risks: offloadability is dynamic and topology-dependent; `respin_work` uses `memcmp()` over `struct mlxsw_sp_span_parms`, so padding/initialization must stay disciplined. Many paths degrade silently to unoffloaded (`dest_port = NULL`) rather than fail hard. Policer base handling depends on shared reference counting and hardware even-ID alignment.
- Study notes: follow the destination resolution path in `mlxsw_sp_span_entry_tunnel_parms_common()` for bridge/VLAN/LAG recursion; compare `mlxsw_sp1_*` vs `mlxsw_sp2_*` tables to see hardware generation capability differences, especially CPU mirroring and global triggers.
