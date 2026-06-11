# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_hw_sequencer_debug.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_hw_sequencer_debug.h`
Public debug header exposing `dcn10_clear_status_bits()` and `dcn10_get_hw_state()`, plus a declaration for `dcn10_log_hw_state()`. Integration is with `struct dc` and a log-buffer context type from core display code. Study note: `dcn10_log_hw_state()` is declared here but not visible in the provided source subset, so its implementation must live elsewhere.
