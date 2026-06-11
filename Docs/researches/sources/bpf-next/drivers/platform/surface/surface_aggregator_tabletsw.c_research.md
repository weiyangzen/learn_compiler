# Research: sources/bpf-next/drivers/platform/surface/surface_aggregator_tabletsw.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_aggregator_tabletsw.c`
Implements SSAM-backed tablet mode switch drivers for KIP and POS posture sources, exposing `SW_TABLET_MODE` through the input subsystem plus a sysfs `state` attribute. The generic framework uses `struct ssam_tablet_sw`, per-device `get_state()/state_name()/state_is_tablet_mode()` ops, notifier-triggered `update_work`, and device-specific request/event definitions for KIP cover state and POS posture queries. Integration is with SSAM requests/events and the input layer; notable risks are that POS currently assumes at most one posture source (`WARN_ON` otherwise) and `tablet_mode_in_slate_state` changes user-visible behavior via module parameter rather than device-specific policy.
