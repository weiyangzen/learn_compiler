# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_syscall.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_syscall.c`
Fork/syscall preservation test for VMX: `vmx_syscall()` repeatedly invokes assembly `test_vmx()` which loads VMX state, performs `fork`, and validates register persistence in parent/child. It integrates with the common harness and uses nested forks to increase scheduling noise; study risk is that failures are coarse `ret/child_ret` outcomes rather than detailed per-register diagnostics.
