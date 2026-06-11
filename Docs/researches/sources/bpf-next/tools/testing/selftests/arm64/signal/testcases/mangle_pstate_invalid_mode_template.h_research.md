# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_template.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_template.h`
- Purpose/role: macro template that emits both the handler and testcase descriptor for invalid-mode sigreturn tests.
- Key symbols/deps/risks: `DEFINE_TESTCASE_MANGLE_PSTATE_INVALID_MODE(_mode)` rewrites `uc->uc_mcontext.pstate` and emits a `tde` with `sig_trig = SIGUSR1`, `sig_ok = SIGSEGV`, `sanity_disabled = true`. Study note: this is pure code-generation infrastructure.
