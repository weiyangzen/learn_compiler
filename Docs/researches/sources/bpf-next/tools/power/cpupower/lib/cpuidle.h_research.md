# Research: sources/bpf-next/tools/power/cpupower/lib/cpuidle.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpuidle.h`
Purpose: public header for cpuidle-related libcpupower APIs.

Important symbols/configuration: declares state inspection/mutation functions and getters for current cpuidle governor and driver.

Dependencies: none beyond standard inclusion.

Integration role: external ABI used by CLI tools and generated bindings.

Risks/study notes: header exposes the unusual negative return-code contract for disable-related functions only by convention, not by named constants.
