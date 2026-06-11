# Research: sources/bpf-next/arch/x86/kernel/cpu/perfctr-watchdog.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/perfctr-watchdog.c`
- Purpose: tiny allocator for NMI-watchdog ownership of perf counter and event-select MSRs across x86 vendors.
- Important symbols: `perfctr_nmi_owner`, `evntsel_nmi_owner`, `nmi_perfctr_msr_to_bit()`, `nmi_evntsel_msr_to_bit()`, exported `reserve_*()` / `release_*()` APIs.
- Dependencies/integration: keys off `boot_cpu_data` vendor/family/features and MSR layout constants from perf/x86 headers; other subsystems use the exported reservation API to avoid conflicting with the NMI watchdog.
- Risks/study notes: return convention is nonstandard (`1` means success or “not managed”, `0` means already owned); unknown mappings fall back to bit `0`; bounds check uses `>` instead of `>=`, so index `NMI_MAX_COUNTER_BITS` would be out of bitmap range.
