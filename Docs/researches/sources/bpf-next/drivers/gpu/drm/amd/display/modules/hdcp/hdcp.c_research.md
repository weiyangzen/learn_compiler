# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.c

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.c`
Purpose: top-level HDCP connection/display manager and state-machine dispatcher.

Important symbols/configuration: error/retry tracking (`push_error_status`), CP-desired checks for HDCP1/2, execution/transition dispatchers, auth/connection reset helpers, display update handling, public APIs (`mod_hdcp_setup`, `teardown`, `add_display`, `remove_display`, `update_display`, `query_display`, `reset_connection`, `process_event`), and `mod_hdcp_signal_type_to_operation_mode`.

Dependencies/integration: depends on `hdcp.h` plus unseen transition/execution/DDC/PSP/log modules. It orchestrates per-link state, per-display topology, timers/callback outputs, and retry-based disabling of HDCP versions.

Risks: correctness depends heavily on external state helpers and transition modules; resets clear broad state aggressively; retry counters can permanently disable HDCP1/2 for a connection after repeated failures; `memcmp`-based “no change” tests assume plain-struct comparability.

Study notes: this file is the control shell around the actual HDCP protocol state machines.
