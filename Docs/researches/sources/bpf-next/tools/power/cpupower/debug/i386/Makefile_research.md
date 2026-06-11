# Research: sources/bpf-next/tools/power/cpupower/debug/i386/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/i386/Makefile`
Purpose: build/install rules for legacy x86 cpufreq debug utilities.

Important symbols/configuration: builds `centrino-decode`, `dump_psb`, `intel_gsic`, and `powernow-k8-decode`; `intel_gsic` links `-llrmi`.

Dependencies: system compiler and optional LRMI library.

Integration role: developer/debug extras outside the main cpupower CLI.

Risks/study notes: architecture- and privilege-specific tools; standalone binaries are not integrated with libcpupower.
