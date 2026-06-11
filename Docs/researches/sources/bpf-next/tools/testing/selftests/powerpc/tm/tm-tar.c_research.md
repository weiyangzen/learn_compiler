# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-tar.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-tar.c`
Purpose: checks TAR rollback/commit semantics across transactions and suspended-state writes. It sets TAR=1 before `tbegin`, repeatedly writes TAR=2 in transaction and TAR=3 while suspended, then inspects TAR after commit or abort using encoded result values 7 or 9. Integration role: functional TM register-state rollback test outside ptrace. Risks/study notes: loop count is user-configurable, and comments note low iteration counts can false-pass due to insufficient exposure.
