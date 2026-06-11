# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-vsx.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-vsx.c`
Purpose: ptrace selftest for VSX/VMX register visibility and checkpoint modification while a transaction is suspended. The child loads checkpoint VSX state, then speculative state, suspends, loads suspended-state values, waits for the tracer, resumes, and checks post-abort register contents with `storevsx()` plus `compare_vsx_vmx()`. Key symbols: global data vectors `fp_load*`, loader stubs `load_vsx*()`, `trace_tm_spd_vsx()`, and ptrace helpers `show_vsx()`, `show_vmx()`, `show_vsx_ckpt()`, `write_vsx_ckpt()`, `write_vmx_ckpt()`. Integration role: exercises both classic VSX/VMX ptrace interfaces and TM checkpoint regsets, ensuring the kernel exposes running suspended state and separate checkpointed state correctly. Risks/study notes: randomized register payloads improve coverage but reduce reproducibility; validation logic relies on the non-obvious VSX/VMX packing rules in `ptrace-vsx.h`, especially endian-sensitive VMX layout.
