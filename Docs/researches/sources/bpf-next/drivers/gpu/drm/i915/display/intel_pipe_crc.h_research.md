# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.h`
- Purpose: exported pipe CRC API with `CONFIG_DEBUG_FS` stubs.
- Important symbols: init, set/verify source, enumerate sources, enable/disable functions.
- Dependencies/integration: lets DRM core/debugfs code call into i915 CRC support only when enabled.
- Risks/study notes: non-debug builds replace most entrypoints with NULL/no-op, so callers must respect the config-dependent interface shape.
