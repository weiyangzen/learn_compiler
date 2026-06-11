# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fwif.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fwif.h`
- Purpose: central GuC firmware interface contract shared across the driver, collecting ABI includes, constants, bitfield helpers, engine-class maps, packed firmware-facing structs, log/capture definitions, and ADS layout.
- Important symbols/config: engine class conversions, `struct guc_ads`, `struct guc_mmio_reg`, `struct guc_log_buffer_state`, capture enums/classes, CT/SLPC-related constants, and numerous packed scheduling/policy descriptors.
- Dependencies/integration: included broadly by CT, capture, log, submission, and power-management code; ABI headers under `abi/` are the authoritative firmware message definitions.
- Risks/study notes: this header is binary-layout critical; `__packed` structs, enum values, and bit positions must stay aligned with GuC firmware; the static class-map arrays create per-translation-unit copies but keep lookup inline and cheap.
