# Research: sources/bpf-next/arch/x86/platform/intel-mid/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-mid/Makefile`
Build manifest for Intel MID, always linking `intel-mid.o` and `pwr.o` under `CONFIG_X86_INTEL_MID`. Integration note: platform setup and south-complex power management are split across those two objects.
