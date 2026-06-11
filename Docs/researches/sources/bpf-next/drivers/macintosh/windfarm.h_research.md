# Research: sources/bpf-next/drivers/macintosh/windfarm.h

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm.h`
Purpose: shared core interface for Windfarm thermal-control components.

Important symbols/configuration: `struct wf_control_ops` / `struct wf_control`; `struct wf_sensor_ops` / `struct wf_sensor`; control types `WF_CONTROL_TYPE_*`; event IDs `WF_EVENT_*`; overtemp helpers `wf_set_overtemp()` / `wf_clear_overtemp()`.

Dependencies: kref, list, notifier, device/module types.

Integration role: defines the registration and lifetime contracts used by Windfarm sensor/control drivers and clients, including notifier-based event distribution.

Risks: notifier callbacks are documented as racy with module lifetime and constrained by internal mutex locking; actual semantics rely on external implementation not shown here.

Study notes: sensor/control values use signed 16.16 fixed-point conventions; inline helpers wrap ops lookups for set/get/min/max behavior.
