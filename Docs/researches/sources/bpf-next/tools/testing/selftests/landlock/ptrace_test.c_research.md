# Research: sources/bpf-next/tools/testing/selftests/landlock/ptrace_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/ptrace_test.c`
- Purpose: verifies Landlock ptrace scoping across parent/child processes, both functional access checks and audit logging.
- Key symbols: `create_domain()` creates a minimal Landlock domain using handled FS access only, relying on scoped-domain semantics rather than FS behavior; `test_ptrace_read()` probes `/proc/<pid>/environ`; `get_yama_ptrace_scope()` folds Yama policy into expectations.
- Configuration: `scoped_base_variants.h` supplies permutations for shared, separate, inherited, and absent domains; Yama scope changes expected `PTRACE_ATTACH`/`PTRACE_TRACEME` results.
- Dependencies: `ptrace(2)`, `/proc`, `prctl(PR_SET_NO_NEW_PRIVS)`, Landlock syscalls, and audit helpers from `audit.h`.
- Integration role: checks that Landlock domain relationships affect ptrace-style read and attach permissions even when unrelated FS rights are used to instantiate the domain.
- Risks/study notes: behavior depends on external Yama configuration; tests degrade to “incomplete” rather than failing when Yama is stricter. Audit test confirms denied `PTRACE_TRACEME` and `PTRACE_ATTACH` emit a single scoped log record.
