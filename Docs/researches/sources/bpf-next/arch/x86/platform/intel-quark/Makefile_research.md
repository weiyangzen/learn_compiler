# Research: sources/bpf-next/arch/x86/platform/intel-quark/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-quark/Makefile`
Build manifest for Intel Quark IMR support: `imr.o` under `CONFIG_INTEL_IMR`, optional `imr_selftest.o` under `CONFIG_DEBUG_IMR_SELFTEST`. Integration is explicit: selftest is separate and only compiled when requested.
