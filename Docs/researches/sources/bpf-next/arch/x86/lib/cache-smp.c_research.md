# Research: sources/bpf-next/arch/x86/lib/cache-smp.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/cache-smp.c`
Exports cache writeback/invalidate helpers that broadcast `wbinvd()` or `wbnoinvd()` across CPUs. Main APIs are `wbinvd_on_cpu()`, `wbinvd_on_all_cpus()`, `wbinvd_on_cpus_mask()`, `wbnoinvd_on_all_cpus()`, and `wbnoinvd_on_cpus_mask()`, using `smp_call_function_single()` / `on_each_cpu*()`. Integration role is small but important for KVM and other subsystems needing cache coherence actions on selected CPUs. Risk/study note: these are heavyweight cross-CPU operations; the KVM-specific exports (`EXPORT_SYMBOL_FOR_KVM`) show direct virtualization usage.
