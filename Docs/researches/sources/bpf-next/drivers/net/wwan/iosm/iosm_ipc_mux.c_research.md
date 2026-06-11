# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.c`
- Purpose: manages the logical MUX object and session/channel lifecycle for WWAN IP multiplexing once the modem reaches runtime.
- Important symbols: `ipc_mux_init`, `ipc_mux_schedule`, `ipc_mux_channel_create`, `ipc_mux_session_open`, `ipc_mux_session_close`, `ipc_mux_deinit`, `ipc_mux_check_n_restart_tx`.
- Dependencies/integration: sits above IMEM channel open/close and below WWAN networking; relies on `mux_codec` for actual packet/command encode-decode and on WWAN callbacks for TX flow control.
- Risks: session/channel state machine is compact but fragile; errors during first-session open transition push the MUX to `MUX_S_ERROR`, and cleanup must handle partially initialized per-session ADB/QLT memory.
- Study notes: this file owns control-plane state, while `mux_codec.c` owns data-plane encoding; keep those responsibilities separate when debugging.
