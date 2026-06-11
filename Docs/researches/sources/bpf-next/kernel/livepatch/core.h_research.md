# Research: sources/bpf-next/kernel/livepatch/core.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/core.h`
- Purpose/integration: small shared header exposing global patch list/mutex and callback helpers used across livepatch core, patching, and transition code.
- Key symbols/deps: `klp_for_each_patch*` iterators, `klp_is_object_loaded()`, and callback wrappers `klp_pre/post_patch_callback()` / `klp_pre/post_unpatch_callback()` which also manage `post_unpatch_enabled`.
- Risks/study notes: callback helpers encode lifecycle policy, especially “only run post-unpatch if pre-patch succeeded”; any caller bypassing these helpers could break callback symmetry.
