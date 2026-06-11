# Research: sources/bpf-next/tools/arch/alpha/include/uapi/asm/errno.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/arch/alpha/include/uapi/asm/errno.h`
- Purpose: Alpha-specific errno number definitions for tools builds.
- Important symbols/configuration: overrides `EAGAIN` from generic base, defines Alpha-specific numeric values for socket/stream/fs/etc errors.
- Dependencies: `asm-generic/errno-base.h`.
- Integration role: provides userspace tools the correct Alpha errno ABI rather than host-generic defaults.
- Risks: numeric mismatches would break ABI-sensitive tools; this file exists specifically to avoid that.
- Study notes: notable quirk is `EDEADLK` using value 11 and `EAGAIN` remapped to 35.
