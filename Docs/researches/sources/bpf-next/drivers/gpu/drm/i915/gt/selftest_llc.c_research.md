# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_llc.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_llc.c`
- Purpose: validates LLC-related GPU-to-CPU/ring frequency table programming on Gen6+ style platforms.
- Important symbols/configuration: `gen6_verify_ring_freq()` reads platform IA/ring constants with `get_ia_constants()`, computes expected values via `calc_ia_freq()`, then checks `GEN6_PCODE_READ_MIN_FREQ_TABLE` entries for every GPU frequency between `min_gpu_freq` and `max_gpu_freq`.
- Dependencies: runtime PM, RPS frequency conversion (`intel_gpu_freq()`), pcode reads (`snb_pcode_read()`), and LLC helpers implied by `struct intel_llc`.
- Integration role: `st_llc_verify()` is a thin wrapper used by other selftest entrypoints to confirm firmware tables agree with driver-side frequency math.
- Risks: failures indicate mismatched platform constants, incorrect pcode table interpretation, or frequency-scaler handling differences on Gen9+ (`GEN9_FREQ_SCALER`).
- Study notes: useful as a narrow consistency check between GT/RPS frequency units and CPU/ring coupling tables.
