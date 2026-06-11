# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-syscall-asm.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-syscall-asm.S`
Purpose: low-level helpers that issue `getppid` via `sc` or `scv`, either in active or suspended transactions. Important symbols: `getppid_tm_active`, `getppid_tm_suspended`, `getppid_scv_tm_active`, `getppid_scv_tm_suspended`, and the inline `scv` encoding macro. Integration role: raw execution engine for `tm-syscall.c`, separating syscall ABI effects from C code. Risks/study notes: active-transaction paths intentionally rely on persistent syscall failure semantics; suspended paths should succeed.
