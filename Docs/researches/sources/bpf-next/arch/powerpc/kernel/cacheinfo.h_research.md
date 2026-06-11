# Research: sources/bpf-next/arch/powerpc/kernel/cacheinfo.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cacheinfo.h`
- Purpose: public declarations for PowerPC cacheinfo hotplug/rebuild hooks.
- Important symbols: `cacheinfo_cpu_online()`, `cacheinfo_cpu_offline()`, `cacheinfo_teardown()`, `cacheinfo_rebuild()`.
- Dependencies: consumers in arch sysfs/hotplug code.
- Integration role: small boundary between generic CPU/sysfs orchestration and the PowerPC cacheinfo implementation.
- Risks/study notes: teardown/rebuild assume callers hold the CPU hotplug lock as enforced in the C implementation, not here.
