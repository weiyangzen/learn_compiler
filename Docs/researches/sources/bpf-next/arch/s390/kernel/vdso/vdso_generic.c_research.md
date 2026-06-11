# Research: sources/bpf-next/arch/s390/kernel/vdso/vdso_generic.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_generic.c`
- Thin wrappers around generic lib/vDSO gettimeofday/clock APIs.
- Includes `lib/vdso/gettimeofday.c` directly and exposes the s390-named entry points that the assembly wrapper exports.
- Integration role: architecture glue between generic clock code and s390 symbol naming.
- Risks/study notes: behavior mostly lives in the included generic file, so local logic is minimal.
