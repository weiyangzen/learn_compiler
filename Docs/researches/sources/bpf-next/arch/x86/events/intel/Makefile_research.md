# Research: sources/bpf-next/arch/x86/events/intel/Makefile

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/intel/Makefile`
- Purpose: Kbuild manifest for Intel x86 perf sources.
- Important symbols/configuration:
  - `obj-$(CONFIG_CPU_SUP_INTEL)` pulls in `core.o`, `bts.o`, `ds.o`, `knc.o`, `lbr.o`, `p4.o`, `p6.o`, `pt.o`.
  - `CONFIG_PERF_EVENTS_INTEL_UNCORE` builds composite target `intel-uncore.o` from `uncore.o`, `uncore_nhmex.o`, `uncore_snb.o`, `uncore_snbep.o`, `uncore_discovery.o`.
  - `CONFIG_PERF_EVENTS_INTEL_CSTATE` builds `intel-cstate.o` from `cstate.o`.
- Integration role:
  - Defines which Intel perf subfeatures are linked and how multi-object PMUs are packaged.
- Risks/study notes:
  - This is build wiring only, but it is the authoritative source for feature-to-object linkage in this directory subset.
