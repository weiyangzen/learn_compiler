# Research: sources/bpf-next/arch/x86/include/asm/posix_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/posix_types.h`
Simple selector that includes `posix_types_32.h` or `posix_types_64.h` based on `CONFIG_X86_32`. Integration role: architecture ABI split for POSIX-visible scalar types. No visible logic beyond config-based dispatch.
