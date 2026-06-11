# Research: sources/bpf-next/include/uapi/linux/string.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/string.h`
Purpose: deliberately routes userspace to libc `string.h` while avoiding kernel-string leakage. Dependency is just `<string.h>` when not building the kernel. Integration role: compatibility shim for UAPI includes that mention `<linux/string.h>`. Risks/study: minimal logic, but it matters for include hygiene.
