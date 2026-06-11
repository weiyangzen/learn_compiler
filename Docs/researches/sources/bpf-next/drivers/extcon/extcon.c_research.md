# Research: sources/bpf-next/drivers/extcon/extcon.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/extcon/extcon.c`
- Purpose: implements the extcon core framework for external connector devices, exposing cable state via sysfs, notifier chains, property APIs, device registration, and DT lookup helpers.
- Important symbols: `extcon_info[]` maps extcon IDs to type/name metadata; `struct extcon_cable` stores per-cable sysfs attributes plus per-type property arrays/bitmaps; `extcon_sync()`, `extcon_set_state[_sync]()`, `extcon_get/set_property[_sync]()`, `extcon_[un]register_notifier[_all]()` are the main exported APIs.
- State model: `edev->state` is a bitmask indexed by `supported_cable[]` position, not by extcon ID. `find_cable_index_by_id()` is therefore on the hot path for most APIs. `check_mutually_exclusive()` enforces mask groups declared by the provider.
- Dependencies: Linux device/sysfs core, notifier chains, `ida` for IDs, `of` helpers under `CONFIG_OF`, and internal struct layout from `extcon.h` plus public enums/ranges from `<linux/extcon-provider.h>`.
- Integration role: provider drivers allocate/register `struct extcon_dev`, populate supported cables and optional exclusivity masks, then update attachment state/properties; consumers subscribe via notifiers or resolve devices by name / OF phandle.
- Risks: many APIs assume `id` is valid into `extcon_info[]`; bad IDs from callers could index metadata unsafely if not validated elsewhere. Property capability setup is not locked in `extcon_set_property_capability()`. `extcon_sync()` allocates a page under spinlock with `GFP_ATOMIC`, then falls back to a bare `KOBJ_CHANGE` on OOM, so userspace may miss `NAME`/`STATE` env details.
- Study notes: registration builds dynamic per-cable sysfs groups (`cable.N/name`, `cable.N/state`) and optional `mutually_exclusive` directory; detach resets property storage with `init_property()`. `edev->name` is taken from `dev_name(edev->dev.parent)` during registration, overriding any prefilled name.
