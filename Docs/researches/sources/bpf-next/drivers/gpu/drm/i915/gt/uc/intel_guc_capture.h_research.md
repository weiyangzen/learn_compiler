# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.h`
- Purpose: public interface for GuC state-capture lifecycle, ADS list generation, runtime capture processing, node matching, and error-state printing.
- Important symbols: `intel_guc_capture_init/destroy/process`, ADS accessors (`getlist`, `getlistsize`, `getnullheader`), and node ownership helpers (`get_matching_node`, `free_node`, `is_matching_engine`).
- Integration/study notes: this header is intentionally thin; the concrete data structures stay private to `intel_guc_capture.c`, which keeps firmware-facing capture layout changes localized.
