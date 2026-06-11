# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_port.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_port.h`
- Purpose: declares the control-port wrapper struct and init/deinit API.
- Important symbols: `struct iosm_cdev` with `wwan_port`, `ipc_imem`, `pcie`, `channel`, and channel ID.
- Dependencies/integration: included by IMEM ops and port implementation; this is the object that WWAN core stores as per-port driver data.
- Risks/study notes: no logic, but it clarifies ownership: WWAN port object is separate from IMEM channel allocation/open state.
