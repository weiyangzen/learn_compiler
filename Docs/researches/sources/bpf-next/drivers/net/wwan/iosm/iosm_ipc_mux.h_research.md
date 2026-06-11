# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.h`
- Purpose: defines the public MUX API, session/state enums, command payload structs, aggregation table formats, and the main `iosm_mux` state structure.
- Important symbols: command IDs, `enum mux_event`, `enum mux_state`, `enum ipc_mux_protocol`, `struct mux_session`, `struct mux_adb`, `struct mux_acb`, `struct iosm_mux`.
- Dependencies/integration: shared by MUX control and codec code; also depends on protocol, WWAN, and IMEM types.
- Risks/study notes: many structs are direct wire-format representations; session arrays are fixed at `IPC_MEM_MUX_IP_SESSION_ENTRIES == 8`, which constrains all higher-level WWAN session handling.
