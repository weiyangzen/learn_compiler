# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mad.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mad.c`
Purpose: MAD-agent support and default MAD-processing behavior for `rdmavt`.

Important symbols: `rvt_process_mad()`, `rvt_create_mad_agents()`, `rvt_free_mad_agents()`, and `rvt_send_mad_handler()`. The default `rvt_process_mad()` returns failure, intentionally requiring real drivers to provide class-specific MAD behavior if needed.

Dependencies/integration: uses `ib_register_mad_agent()`/`ib_unregister_mad_agent()` and optional driver callbacks for agent lifecycle notification. Each port gets an SMI MAD agent.

Risks/study notes: this file is mostly framework glue; the important observation is that MAD support is opt-in/driver-specific beyond agent creation.
