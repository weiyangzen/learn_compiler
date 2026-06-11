# Research: sources/bpf-next/tools/include/linux/types.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/types.h`
Purpose: central userspace kernel-type shim used by the `tools/include/linux` tree.

Important symbols/configuration: integer aliases (`u64`, `s32`, etc.), `gfp_t` enum, endian-tagged types, `atomic_t`, `atomic_long_t`, alignment helpers, `struct list_head` / hlist definitions. Defines `__force`, `__must_check`, `__cold` as mostly empty markers.

Dependencies/integration: pulls in `<asm/types.h>` and `<asm/posix_types.h>`; many other tool headers depend on it for ABI-sized types and container structs.

Risks/study notes: `gfp_t` is an enum here, unlike kernel bitmask typing; sparse/checker annotations are largely inert in userspace.
