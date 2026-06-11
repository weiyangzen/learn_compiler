# Research: sources/bpf-next/tools/testing/selftests/x86/sigaltstack.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/sigaltstack.c`
Purpose: validates kernel-enforced minimum alternate signal stack sizing using `AT_MINSIGSTKSZ` and `sigaltstack()`. Important symbols: `ENFORCED_MINSIGSTKSZ`, fallback `AT_MINSIGSTKSZ`, `setup_altstack()`, `test_sigaltstack()`, `sigsegv`/`sigalrm` handlers with `sigsetjmp/siglongjmp`. Dependencies/integration: uses `getauxval`, `mmap(MAP_STACK)`, and `helpers.h` signal handler helpers. Risks/study notes: expected outcome flips on `size > at_minstack_size`; it intentionally provokes either successful `SIGALRM` delivery on altstack or `SIGSEGV` when the stack is insufficient, so the threshold comparison is the key kernel contract under test.
