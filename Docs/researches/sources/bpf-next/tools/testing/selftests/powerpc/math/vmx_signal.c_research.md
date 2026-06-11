# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_signal.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_signal.c`
Tests VMX signal-context save/restore by running `preempt_vmx()` workers and asynchronously sending `SIGUSR1`; the handler inspects `ucontext_t`/`mcontext_t` and compares `mc->v_regs->vrregs[20..31]` against TLS `varray`. It depends on Linux signal frame layout and Altivec context support; main risks are async-unsafe `printf()` in the handler and shared `bad_context` being process-global.
