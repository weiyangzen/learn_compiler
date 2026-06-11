# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_event.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_event.c`
- Purpose: stringify and rate-limit Komeda hardware event/error reporting.
- Important symbols/configuration: `komeda_sprintf`, `evt_str`, `is_new_frame`, `komeda_print_events`.
- Dependencies/integration: consumes `struct komeda_events` from IRQ handling and uses `mdev->err_verbosity` policy bits from `komeda_dev.h`.
- Risks/study notes: uses a function-local static `en_print` for coarse rate limiting, so behavior is global to the module instance rather than per-CRTC/per-device. Good file to inspect when logs seem missing or duplicated.
