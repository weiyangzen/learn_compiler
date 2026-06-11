# Research: sources/bpf-next/samples/livepatch/livepatch-shadow-fix1.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-shadow-fix1.c`
- Purpose: first livepatch fix for `livepatch-shadow-mod`, using shadow variables to remember and free previously leaked allocations.
- Key symbols: shadow ID `SV_LEAK`; `shadow_leak_ctor()` stores the leaked pointer inside shadow storage; patched `livepatch_fix1_dummy_alloc()` allocates both dummy and leak, then binds the leak pointer via `klp_shadow_alloc()`; patched `livepatch_fix1_dummy_free()` retrieves and frees the shadowed leak.
- Dependencies/integration: targets module `"livepatch_shadow_mod"` and uses the livepatch shadow-variable API.
- Risks/study notes: exit calls `klp_shadow_free_all(SV_LEAK, ...)`, which is important for residual in-flight objects; this file demonstrates “extending” an existing structure without changing its definition.
