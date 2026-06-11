# Research: sources/bpf-next/arch/x86/include/asm/intel_punit_ipc.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/intel_punit_ipc.h`
Defines Intel P-Unit IPC command namespaces, command codes, error codes, and the `intel_punit_ipc_command()` API with a stub when disabled. It is firmware/platform-control plumbing; callers must treat command values as protocol constants and handle `-ENODEV` when the subsystem is absent.
