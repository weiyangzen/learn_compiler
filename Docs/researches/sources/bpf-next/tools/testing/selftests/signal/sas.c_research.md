# Research: sources/bpf-next/tools/testing/selftests/signal/sas.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/signal/sas.c`
Purpose: tests `sigaltstack(SS_ONSTACK | SS_AUTODISARM)` and verifies altstack is disabled during the handler so `swapcontext()` can safely switch away without later signal reuse corrupting the stack. Important symbols: global alt/user stacks, `my_usr1`, `my_usr2`, `switch_fn`, use of `current_stack_pointer.h`, and checks of `sigaltstack()` state before/during/after signals. Dependencies/integration: requires `SA_ONSTACK`, `swapcontext`/`setcontext`, `getauxval(AT_MINSIGSTKSZ)`, and kselftest helpers. Risks/study notes: runtime behavior depends on kernel support for `SS_AUTODISARM`; the test intentionally probes stack corruption by searching for prior handler-local data.
