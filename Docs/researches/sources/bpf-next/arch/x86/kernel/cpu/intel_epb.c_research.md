# Research: sources/bpf-next/arch/x86/kernel/cpu/intel_epb.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/intel_epb.c`
- Purpose: persists and exposes Intel EPB (`MSR_IA32_ENERGY_PERF_BIAS`) values across CPU hotplug and system sleep/resume, and applies a kernel-chosen default when firmware leaves EPB at `0`.
- Important symbols: per-CPU `saved_epb`, `intel_epb_save()`, `intel_epb_restore()`, sysfs attribute `energy_perf_bias`, CPUHP callbacks `intel_epb_online()` / `intel_epb_offline()`, and `intel_epb_init()`.
- Dependencies/config: requires `X86_FEATURE_EPB`; uses CPU hotplug state `CPUHP_AP_X86_INTEL_EPB_ONLINE`, `syscore` suspend/resume hooks, `rdmsrq_on_cpu()` / `wrmsrq_on_cpu()`, and CPU match table `intel_epb_normal[]` to adjust the “normal” preset on some VFMs.
- Integration role: late initcall installs lifecycle hooks so EPB is restored when CPUs reappear and exposed under each CPU device’s `power/energy_perf_bias` sysfs group.
- Risks/study notes: restore path writes raw MSR low nibble while preserving other bits; “first online” heuristic assumes firmware EPB `0` means uninitialized and rewrites it to “normal”, which is policy, not just state restoration.
