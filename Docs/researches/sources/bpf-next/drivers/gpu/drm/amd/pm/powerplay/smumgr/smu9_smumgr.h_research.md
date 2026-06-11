# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.h

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.h`
Purpose: public declarations for the small SMU9 transport API.

Important symbols/configuration: exposes `smu9_is_smc_ram_running`, `smu9_send_msg_to_smc`, `smu9_send_msg_to_smc_with_parameter`, and `smu9_get_argument`.

Dependencies: relies on `struct pp_hwmgr` from transitive includes.

Integration role: lets other Vega power-management code bind to the SMU9 mailbox helpers without seeing implementation details.

Risks: none beyond the transport semantics inherited from the `.c` file.

Study notes: header is intentionally tiny because the backend carries little local state here.
