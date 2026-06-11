# Research: sources/bpf-next/include/linux/livepatch_external.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/livepatch_external.h`
- Purpose: external/livepatch-tooling-facing definitions for naming conventions, callbacks, and compact metadata records consumed by livepatch generation tooling.
- Important symbols: relocation/symbol section prefixes, callback symbol prefixes, callback typedefs, `struct klp_callbacks`, and compact `klp_func_ext` / `klp_object_ext`.
- Dependencies/integration: consumed by objtool/livepatch module build flows, then translated into core `klp_*` structures before `klp_enable_patch()`.
- Risks/study notes: `klp_object_ext` carries `nr_funcs`, unlike the sentinel-terminated in-kernel static format; callback execution guarantees are asymmetric, with only `pre_patch` always attempted if present.
