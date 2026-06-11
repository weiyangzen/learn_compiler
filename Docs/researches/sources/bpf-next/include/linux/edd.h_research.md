# Research: sources/bpf-next/include/linux/edd.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/edd.h`
Very small wrapper exposing the BIOS Enhanced Disk Drive Services data structure from UAPI and the global `edd` instance. Integration role is x86 boot-time firmware disk enumeration handoff into runtime firmware code. Risk/study note: comments stress that bootloader/setup code is size-sensitive to these structures, so layout compatibility is crucial.
