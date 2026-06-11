# Research: sources/bpf-next/drivers/extcon/extcon.h

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/extcon/extcon.h`
- Purpose: internal extcon header defining `struct extcon_dev`, the framework-owned fields providers must not initialize, and the sysfs/notifier state carried by a registered extcon device.
- Important symbols: `supported_cable` is terminated by `EXTCON_NONE`; `mutually_exclusive` is terminated by `0`; `nh_all` and `nh` are notifier heads; `state` is the attachment bitmap; `extcon_dev_type`, `cables`, and `attr_g_muex` back the generated sysfs layout.
- Dependencies: includes `<linux/extcon-provider.h>` for public extcon IDs, property enums, and provider-facing declarations; relies on forward declaration of `struct extcon_cable` implemented privately in `extcon.c`.
- Integration role: acts as the contract between public provider code and the core implementation in `extcon.c`; comments are operationally important because several fields are overwritten during `extcon_dev_register()`.
- Risks: comment says `name` falls back to parent name if `NULL`, but current implementation in `extcon.c` unconditionally assigns parent name at registration, so custom names are effectively ignored in the visible code.
- Study notes: lock comment says it serializes registration and protects state, but actual global registration serialization is mostly via `extcon_dev_list_lock`; per-device `spinlock_t lock` is primarily for state/property/notifier access and IRQ-safe callers.
