# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/compat/generic-events.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/compat/generic-events.json`
Provides a compact compatibility event set for PowerPC with canonical `PM_*` names such as cycles, completed instructions, TLB misses, branches, L1 misses, and load/store completion. Important symbols are raw event codes in the PowerPC style and descriptions written for broad compatibility rather than one chip generation. Dependencies are the PowerPC perf backend and these event names being accepted across multiple processors. Integration role is a lowest-common-denominator PowerPC event namespace. Risk is that “generic” on PowerPC still hides microarchitecture-specific details and may not align perfectly with newer POWER10-specific files. Study note: several events here are echoed or refined in the dedicated POWER10 directories.
