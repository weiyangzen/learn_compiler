# Research: sources/bpf-next/include/linux/capability.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/capability.h`
Purpose: kernel capability type/model and privilege query API. Important symbols are `kernel_cap_t`, capability set algebra helpers (`cap_raise`, `cap_intersect`, `cap_issubset`, etc.), predefined masks (`CAP_FS_MASK`, `CAP_VALID_MASK`), CONFIG_MULTIUSER-gated `capable()`/`ns_capable()` APIs, and helpers like `perfmon_capable()`/`bpf_capable()`. Dependencies include UAPI capability numbers, uid/gid types, bits, and inode/idmap types; integration role is the core authorization vocabulary across the kernel. Risk/study notes: single-`u64` `kernel_cap_t` assumes `CAP_LAST_CAP` bounds, and non-multiuser builds intentionally short-circuit most checks to `true`.
