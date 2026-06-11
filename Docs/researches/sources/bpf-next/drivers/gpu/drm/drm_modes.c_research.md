# Research: sources/bpf-next/drivers/gpu/drm/drm_modes.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_modes.c`
Purpose: Implements DRM display mode creation, transformation, comparison, validation, sorting, command-line parsing, DT/videomode conversion, and analog/CVT/GTF modeline generation.

Important symbols/configuration:
- Mode allocation/lifecycle: `drm_mode_create()`, `drm_mode_destroy()`, `drm_mode_duplicate()`.
- Generators: `drm_analog_tv_mode()`, `drm_cvt_mode()`, `drm_gtf_mode_complex()`, `drm_gtf_mode()`.
- Conversion helpers: `drm_display_mode_from_videomode()`, `drm_display_mode_to_videomode()`, `drm_mode_convert_to_umode()`, `drm_mode_convert_umode()`.
- Naming/timing: `drm_mode_set_name()`, `drm_mode_vrefresh()`, `drm_mode_set_crtcinfo()`, `drm_mode_get_hv_timing()`.
- Matching/validation: `drm_mode_match()`, `drm_mode_equal*()`, `drm_mode_validate_driver()`, `drm_mode_validate_size()`, `drm_mode_validate_ycbcr420()`, `drm_mode_prune_invalid()`.
- Connector list management and ordering: `drm_connector_list_update()`, `drm_mode_sort()`.
- Command-line parsing: `drm_mode_parse_command_line_for_connector()` and its helpers; named TV modes are hardcoded in `drm_named_modes`.

Dependencies:
- DRM mode/core/device/EDID APIs.
- Optional videomode/OF helpers behind `CONFIG_VIDEOMODE_HELPERS` and `CONFIG_OF`.
- Linux list sorting, fb timing macros, overflow helpers, and DT display timing conversion.

Integration role:
- Core ABI translation layer between kernel mode objects, userspace `drm_mode_modeinfo`, DT timing descriptions, and generated fallback modes.
- Common policy engine for accepting/rejecting, deduplicating, and prioritizing connector mode lists.

Risks:
- Integer arithmetic and rounding dominate CVT/GTF/analog generation; small mistakes here change exposed timings.
- `drm_mode_parse_command_line_for_connector()` is permissive but syntax-sensitive; mixed extras/options/named modes have many edge cases.
- `drm_mode_convert_umode()` accepts some legacy garbage in `type` by masking, but still strictly validates aspect-ratio bits and mode sanity.
- Analog TV mode generation intentionally relaxes checks for some BT.601-like cases at 13.5 MHz.

Study notes:
- The file has two personalities: timing math/generation and mode-list/userspace plumbing.
- `drm_mode_set_crtcinfo()` is the key place where interlace/doublescan/vscan/stereo transform logical timings into CRTC timings.
- `drm_connector_list_update()` preserves existing modes when equal, merges type bits, and replaces stale modes; useful for understanding reprobe behavior.
