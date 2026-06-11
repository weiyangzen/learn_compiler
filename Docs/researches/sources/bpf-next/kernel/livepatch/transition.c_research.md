# Research: sources/bpf-next/kernel/livepatch/transition.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/transition.c`
- Purpose/integration: orchestrates safe per-task switching between old and new function sets during patch/unpatch transitions.
- Key symbols/deps: global `klp_transition_patch`, `klp_target_state`, delayed work `klp_transition_work`, scheduler hook gate `klp_sched_try_switch_key`, stack inspection path `klp_check_stack()`/`klp_try_switch_task()`, lifecycle functions `klp_init_transition()`, `klp_start_transition()`, `klp_try_complete_transition()`, `klp_reverse_transition()`, `klp_force_transition()`. Depends on `patch.c` func stacks and `core.c` patch state.
- Risks/study notes: correctness depends on task flags (`TIF_PATCH_PENDING`), explicit memory barriers, and reliable stack traces; force mode knowingly breaks consistency guarantees; replacement-patch cleanup is deferred until all tasks switch, then old patches/NOPs are removed asynchronously.
