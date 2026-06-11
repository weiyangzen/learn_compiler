# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.h

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.h`
- Purpose: public interface for the GuC submission backend plus a few capability helpers.
- Important exports: init/enable/disable/fini, per-engine setup, debug printers, busyness park/unpark, pending-message wait, flush work, and `intel_guc_virtual_engine_has_heartbeat()`.
- Configuration surface: inline helpers define `supported`, `wanted`, and `used` in terms of `guc->submission_supported`, `guc->submission_selected`, and overall GuC usage.
- Dependencies: depends only on `intel_guc.h` and forward declarations; `intel_uc.h` uses these helpers to express higher-level uC policy.
- Integration role: this is the boundary `intel_uc.c` and engine setup code use to manage submission mode.
- Risk/study note: header intentionally exposes policy/state only indirectly; most behavior is hidden in the `.c`, so review inline “wanted/used” semantics when analyzing enablement bugs.
