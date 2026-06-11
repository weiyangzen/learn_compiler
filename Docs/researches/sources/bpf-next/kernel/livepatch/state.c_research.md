# Research: sources/bpf-next/kernel/livepatch/state.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/state.c`
- Purpose/integration: compatibility checker for livepatch-managed system state metadata (`struct klp_state`), especially for cumulative vs non-cumulative patches.
- Key symbols/deps: `klp_get_state()`, `klp_get_prev_state()`, internal `klp_is_state_compatible()`, exported `klp_is_patch_compatible()`. Depends on global patch ordering and `klp_transition_patch`.
- Risks/study notes: compatibility policy is simple but strict: replace patches must cover all prior modified states, and newer versions must be monotonic. `klp_get_prev_state()` is only valid during transition.
