# Research: sources/bpf-next/include/uapi/linux/sysctl.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sysctl.h`
Purpose: binary sysctl interface definitions and the global numeric namespace for legacy sysctl paths. Important symbols: `struct __sysctl_args`, top-level `CTL_*` enums, and huge sub-enum trees for kernel/vm/net/fs/dev/abi and protocol-specific tunables; depends on `<linux/const.h>`, `<linux/types.h>`, and `<linux/compiler.h>`. Integration role: stable numeric ABI for the deprecated `sysctl()` syscall and some tooling assumptions. Risks/study: comments explicitly forbid renumbering; many entries are obsolete placeholders preserved solely for ABI compatibility.
