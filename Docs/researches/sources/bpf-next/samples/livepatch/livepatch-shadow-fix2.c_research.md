# Research: sources/bpf-next/samples/livepatch/livepatch-shadow-fix2.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-shadow-fix2.c`
- Purpose: second livepatch layer that adds per-object check counters via shadow variables and incorporates the leak fix behavior.
- Key symbols: `SV_COUNTER`; patched `livepatch_fix2_dummy_check()` lazily allocates/increments a counter with `klp_shadow_get_or_alloc()`; patched `livepatch_fix2_dummy_free()` frees both leak and counter shadows and logs the final counter.
- Dependencies/integration: also targets `"livepatch_shadow_mod"` and composes conceptually on top of fix1.
- Risks/study notes: this is the best sample for shadow variables attached to already-live objects; counter allocation uses `GFP_NOWAIT`, so missed counter creation is tolerated.
