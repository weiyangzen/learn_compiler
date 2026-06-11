# Research: sources/bpf-next/arch/x86/include/asm/amd/hsmp.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/amd/hsmp.h`
- Purpose: thin wrapper for AMD HSMP messaging support.
- Important symbols/config: `hsmp_send_message()` declaration or `-ENODEV` stub based on `CONFIG_AMD_HSMP`.
- Dependencies/integration: includes UAPI HSMP definitions and provides a stable in-kernel call site.
- Risks/study notes: purely config-gated; callers must handle `-ENODEV`.
