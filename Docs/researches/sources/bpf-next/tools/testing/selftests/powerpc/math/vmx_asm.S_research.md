# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_asm.S

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_asm.S`
Provides VMX state helpers: `check_vmx` compares saved vectors against non-volatile `v20-v31`, `test_vmx` loads VMX state, forks, and verifies preservation, and `preempt_vmx` loops checking state until a shared stop flag clears. It depends on `basic_asm.h`/`vmx_asm.h` macros, Altivec calling rules, and aligned stack save areas; the critical study point is that only non-volatile VMX registers are checked.
