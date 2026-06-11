# Research: sources/bpf-next/arch/x86/kernel/cpuid.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpuid.c`
Implements the `/dev/cpu/%d/cpuid` character device for raw CPUID access on a chosen CPU. Core symbols are `cpuid_read()` using `smp_call_function_single_async()`, `cpuid_open()` validating CPU availability and CPUID support, the `cpuid_class`, and hotplug-driven device creation/destruction. Dependencies are module infrastructure, CPU hotplug (`cpuhp_setup_state`), SMP cross-calls, usercopy, and the fixed `CPUID_MAJOR`. Integration role is a user/kernel ABI for low-level CPU introspection; risks are synchronous remote execution on target CPUs, strict 16-byte read granularity, and potential CPU-offline/open races mitigated by open-time checks plus hotplug-managed device nodes. Study note: file position encodes `%eax` in low 32 bits and `%ecx` in high 32 bits.
