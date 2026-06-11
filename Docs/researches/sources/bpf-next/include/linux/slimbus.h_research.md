# Research: sources/bpf-next/include/linux/slimbus.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/slimbus.h`
- **Purpose:** Public kernel interface for SLIMbus devices, drivers, value/information-element transfers, and audio stream setup.
- **Important symbols/configuration:** `struct slim_eaddr`, `enum slim_device_status`, `struct slim_device`, `struct slim_driver`, `struct slim_val_inf`, `struct slim_stream_config`, `slim_driver_register()`, `module_slim_driver()`, `slim_xfer_msg()`, `slim_read*()/write*()`, and stream lifecycle helpers (`slim_stream_allocate/prepare/enable/disable/unprepare/free`).
- **Dependencies:** Device model, module infrastructure, completions, OF/device tables, and audio-style stream semantics (`direction`, channel/port mapping).
- **Integration role:** Bridges generic driver-model registration with SLIMbus-specific addressing, logical-address acquisition, management messages, and stream runtime setup.
- **Risks:** `slim_val_inf.num_bytes` is constrained to fit SLIMbus slice size; callers need to respect that. Device availability and logical address validity are explicit state in `slim_device`. Stream configuration assumes 1:1 channel/port mapping and bounded channel/port counts.
- **Study notes:** The header is interface-only; the key mental model is that control-plane messaging (`slim_xfer_msg`) and data-plane stream setup (`slim_stream_*`) are separate.
