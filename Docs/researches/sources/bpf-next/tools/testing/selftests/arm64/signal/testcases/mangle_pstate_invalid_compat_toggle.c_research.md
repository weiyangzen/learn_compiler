# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_compat_toggle.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_compat_toggle.c`
- Purpose/role: edits `uc_mcontext.pstate` inside a signal handler to toggle `PSR_MODE32_BIT`, expecting kernel rejection on return.
- Key symbols/deps/risks: `mangle_invalid_pstate_run()` mutates the live `ucontext_t`; `sig_trig = SIGUSR1`, `sig_ok = SIGSEGV`. Study note: this is one of several direct kernel `valid_user_regs()` adversarial tests.
