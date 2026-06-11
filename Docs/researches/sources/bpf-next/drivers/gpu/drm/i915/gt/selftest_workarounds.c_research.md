# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_workarounds.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_workarounds.c`
- Purpose/integration: GT selftests for i915 workaround programming and engine whitelist behavior. `intel_workarounds_live_selftests()` registers checks for dirty whitelist writes, reset persistence, per-context isolation, and WA list verification across GPU/engine reset paths.
- Key symbols/deps/risks: request helpers (`request_add_sync()`, `request_add_spin()`), whitelist readers/writers (`read_nonprivs()`, `check_whitelist()`, `check_dirty_whitelist()`), reset probes (`check_whitelist_across_reset()`), and WA snapshot/verify helpers (`reference_lists_*()`, `verify_wa_lists()`). Heavily depends on selftest scaffolding, MI command emission, spinner requests, GGTT scratch/batch VMAs, and runtime PM; failures can wedge the GT or turn timeouts into `-EIO`, and several platform quirks are hard-coded (`wo_registers`, pardon/write-only exceptions).
