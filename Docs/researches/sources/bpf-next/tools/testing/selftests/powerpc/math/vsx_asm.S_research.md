# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_asm.S

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_asm.S`
VSX analog of the VMX preemption helper: `check_vsx` stores live VSX state into the second half of the supplied array and calls C `vsx_memcmp()`, while `preempt_vsx` loads state, atomically decrements a startup counter, then loops checking until stopped. Dependencies are `load_vsx`/`store_vsx` from `vsx_asm.h` and the array-layout contract with C; key study note is that correctness relies on the buffer holding both expected and captured halves.
