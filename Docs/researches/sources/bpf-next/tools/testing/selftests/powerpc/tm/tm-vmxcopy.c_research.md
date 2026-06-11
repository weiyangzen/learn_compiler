# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-vmxcopy.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-vmxcopy.c`
Purpose: checks that kernel VMX copy loops do not leak suspended transactional vector state into checkpointed state on abort. It writes one vector value, starts+suspends a transaction, zeroes the vector, triggers a kernel page-copy path via mapped file access, aborts, and compares the vector afterward. Dependencies: temp file + private mapping, VSX load/store instructions, HTM, and ppc64le requirement. Integration role: regression test for interaction between kernel VMX save/copy helpers and TM rollback. Risks/study notes: the kernel interaction is indirect (`std` to mapped memory causing copy/page activity), so understanding why this exercises VMX copy paths requires the comment.
