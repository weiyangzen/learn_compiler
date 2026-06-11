# Research: sources/bpf-next/arch/s390/kernel/vdso/vdso.h

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vdso.h`
- Local header declaring s390 vDSO entry points: `getcpu`, `gettimeofday`, `clock_gettime`, `clock_getres`, and `__kernel_getrandom`.
- Pulls in `vdso/datapage.h` for shared vDSO data definitions.
- Integration role: shared declarations for vDSO C sources.
- Risks/study notes: function signatures are userspace ABI surface inside the built DSO.
