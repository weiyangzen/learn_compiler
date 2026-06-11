# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-vsx.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-vsx.c`
Purpose: baseline ptrace test for non-TM VSX/VMX register read/write. The tracee loads `fp_load`, waits for the parent, then stores registers and compares them against `fp_load_new` after the tracer overwrites them. Important symbols: shared-memory flags, `trace_vsx()`, `show_vsx()`, `show_vmx()`, `write_vsx()`, `write_vmx()`, and `compare_vsx_vmx()`. Integration role: provides the simpler non-transactional ABI check that the TM-specific variants build on conceptually. Risks/study notes: the test requires VSX hardware and depends on assembler helper routines `loadvsx()`/`storevsx()` defined elsewhere.
