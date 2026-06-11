# Research: sources/bpf-next/arch/sparc/Kconfig.debug

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/Kconfig.debug`
Purpose: SPARC-specific debug/tracing knobs. Important symbols/config: `DEBUG_DCFLUSH`, `MCOUNT`, `HAVE_HARDLOCKUP_DETECTOR_SPARC64`, `HARDLOCKUP_DETECTOR_SPARC64`. Dependencies: `SPARC64`, `DEBUG_KERNEL`, `FUNCTION_TRACER`, `HAVE_NMI`. Integration role: gates ftrace frame-pointer use and the legacy SPARC64 hardlockup detector wiring. Risks/study notes: comments note the hardlockup detector does not fully use common infrastructure interfaces.
