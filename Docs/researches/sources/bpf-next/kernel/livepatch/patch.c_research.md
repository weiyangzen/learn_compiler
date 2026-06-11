# Research: sources/bpf-next/kernel/livepatch/patch.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/patch.c`
- Purpose/integration: runtime function redirection engine. Manages `klp_ops` stacks per original function and installs/removes ftrace handlers that redirect execution to replacement functions.
- Key symbols/deps: `klp_ftrace_handler()` chooses active/new/previous/original implementation based on `func_stack`, `func->transition`, and `current->patch_state`; `klp_patch_func()` registers `ftrace_ops`; `klp_unpatch_func()` unregisters last handler or pops one stack entry. Depends on `transition.c` state model and `patch.h`/`core.h`.
- Risks/study notes: RCU/list semantics are central; handler assumes `func_stack` never becomes empty before `unregister_ftrace_function()` grace period; NOP entries intentionally suppress IP rewrite to restore original execution during replace transitions.
