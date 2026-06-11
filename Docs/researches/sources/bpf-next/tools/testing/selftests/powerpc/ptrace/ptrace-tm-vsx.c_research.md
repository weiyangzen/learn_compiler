# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-vsx.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-vsx.c`
Purpose: VSX/VMX ptrace test for normal TM context, analogous to `ptrace-tm-tar.c`. The child loads checkpoint VSX values, then transactional values, signals the parent while suspended, and after abort verifies that checkpointed values rewritten by the tracer are restored into architectural state. Important symbols: `fp_load`, `fp_load_ckpt`, `fp_load_ckpt_new`, `trace_tm_vsx()`, `load_vsx_vmx()`, and checkpoint regset writers `write_vsx_ckpt()`/`write_vmx_ckpt()`. Integration role: confirms kernel separation of live VMX/VSX state versus TM checkpoint VMX/VSX regsets. Risks/study notes: data layout verification is split across VSX and VMX helper functions, so debugging failures requires checking both halves of the register file and the endian-dependent mapping.
