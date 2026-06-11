# Research: sources/bpf-next/include/uapi/asm-generic/errno-base.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/errno-base.h`
- Purpose: defines base POSIX/Linux errno values 1 through 34.
- Important symbols/config: foundational constants such as `EPERM`, `ENOENT`, `EINTR`, `EACCES`, `EINVAL`, `ENOSPC`, `ERANGE`.
- Dependencies/integration: included by generic `errno.h` and widely consumed across user/kernel ABI.
- Risks/study notes: numeric stability is critical; this is pure ABI surface.
