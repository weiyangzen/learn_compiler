# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_reset.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_reset.c`
- Purpose: focused reset selftests for full-GT resets, engine resets, wedged-device recovery, atomic reset paths, and stolen-memory preservation during reset.
- Important symbols/configuration: `__igt_reset_stolen()` CRCs all stolen-memory pages through the GGTT error-capture slot before and after reset to detect clobber. `igt_global_reset()`, `igt_wedged_reset()`, `igt_atomic_reset()`, and `igt_atomic_engine_reset()` exercise reset entrypoints in normal and atomic contexts.
- Dependencies: runtime PM, stolen-memory/GGTT mapping, CRC32, spinner requests, global reset lock, atomic-phase helpers, and low-level reset routines (`intel_gt_reset_all_engines()`, `__intel_engine_reset_bh()`).
- Integration role: ensures reset operations neither fail to update accounting nor corrupt unreserved stolen memory, and remain callable inside the atomic contexts used by lower-level reset machinery.
- Risks: stolen-memory validation only treats pages outside `mm.stolen` allocations as “unused” and reports clobber there; reserved regions may legitimately differ. Atomic tests disable/enable tasklets and enter critical sections directly, so they are sensitive to lock ordering and BH assumptions.
- Study notes: `__igt_reset_stolen()` is the distinctive part; it checks data preservation side effects rather than just reset completion.
