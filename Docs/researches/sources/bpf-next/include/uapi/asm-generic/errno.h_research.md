# Research: sources/bpf-next/include/uapi/asm-generic/errno.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/errno.h`
- Purpose: extends base errno definitions with the broader Linux error namespace.
- Important symbols/config: defines `ENOSYS` with a comment explaining why real syscalls should avoid returning it, aliases like `EWOULDBLOCK`, and many networking/filesystem/security errors up to `EHWPOISON`.
- Dependencies/integration: canonical generic errno ABI for architectures using asm-generic values.
- Risks/study notes: comments around `ENOSYS` are operationally important because they explain semantic expectations, not just numbers.
