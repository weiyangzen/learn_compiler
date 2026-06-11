# Research: sources/bpf-next/arch/x86/platform/geode/geode-common.h

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/geode/geode-common.h`
Small ABI header defining `struct geode_led` and the two init-time helper entry points. Integration role is to decouple board detection files from the software-node implementation; no hidden policy beyond “pin plus default_on”.
