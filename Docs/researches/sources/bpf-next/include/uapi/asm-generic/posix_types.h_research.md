# Research: sources/bpf-next/include/uapi/asm-generic/posix_types.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/posix_types.h`
- Purpose: base generic kernel/user shared scalar typedefs and foundational POSIX-ish kernel types.
- Important symbols/config: defines `__kernel_*` scalar families, with `__BITS_PER_LONG` determining `size_t/ssize_t/ptrdiff_t`; also defines `__kernel_off_t`, `__kernel_loff_t`, time types, fsid, and UID/GID widths.
- Dependencies/integration: one of the deepest dependency roots in the UAPI header stack.
- Risks/study notes: many later ABI structs rely on these exact typedefs; any architecture override must preserve layout expectations.
