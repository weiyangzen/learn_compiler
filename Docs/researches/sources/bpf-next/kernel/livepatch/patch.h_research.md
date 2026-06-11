# Research: sources/bpf-next/kernel/livepatch/patch.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/patch.h`
- Purpose/integration: declares `struct klp_ops` and patch/unpatch APIs used by core and transition code.
- Key symbols/deps: `struct klp_ops` holds global list node, per-original-function `func_stack`, and `ftrace_ops`; exported helpers are `klp_find_ops()`, `klp_patch_object()`, `klp_unpatch_object(s)`.
- Risks/study notes: header comments explain the stack-based instantaneous version switching model; understanding `func_stack` ordering is necessary before reading transition logic.
