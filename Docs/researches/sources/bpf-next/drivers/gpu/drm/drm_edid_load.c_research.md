# Research: sources/bpf-next/drivers/gpu/drm/drm_edid_load.c

Source group: `group-001630-66ad2e432f96`
Grouped report: `Docs/researches/groups/group-001630-66ad2e432f96_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_edid_load.c`
- Purpose: optional EDID injection via firmware instead of probing the monitor, controlled by the module parameter `edid_firmware`.
- Important symbols/configuration: `edid_firmware` is a writable module string param; `drm_edid_load_firmware()` parses comma-separated entries, supports `connector_name:firmware_blob` selectors plus a connector-agnostic fallback, and returns a validated `struct drm_edid`; `edid_load()` performs `request_firmware()`, `drm_edid_alloc()`, and `drm_edid_valid()` checks.
- Dependencies: Linux firmware loader, connector/device naming, DRM EDID allocation/validation, and kernel string helpers (`strsep`, `strchr`, `kstrdup`).
- Integration role: this is consumed by the main EDID path through `drm_edid_override_get()` in `drm_edid.c`, after debugfs override and before physical EDID reads. It lets testing, bring-up, and broken hardware bypass DDC entirely.
- Risks: matching is name-prefix based up to `:` rather than explicit full-name equality; malformed lists fall back to the last connector-less entry; only a trailing newline on the chosen filename is trimmed; invalid firmware contents are rejected after allocation, so firmware presence alone is not enough.
- Study notes: this file is intentionally narrow. The key behavior is precedence and selection policy, not parsing complexity.
