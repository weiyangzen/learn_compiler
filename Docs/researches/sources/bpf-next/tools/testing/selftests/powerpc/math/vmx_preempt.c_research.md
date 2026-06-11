# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_preempt.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_preempt.c`
Threaded stress test for VMX preservation across preemption: per-thread TLS `varray` is randomized, passed into `preempt_vmx()`, and many worker threads spin long enough to encourage context switches. Dependencies are pthreads, `utils.h`, and the assembly loop; risk is acknowledged in comments, since success is probabilistic and only failure is strong evidence.
