# Research: sources/bpf-next/arch/s390/kernel/vdso/vgetrandom.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vgetrandom.c`
- s390 vDSO `getrandom` front-end.
- Uses `__cvdso_getrandom()` when facility 129 exists; otherwise falls back to the real syscall via `getrandom_syscall()`.
- Contains the standard opaque-state probe case returning `-ENOSYS` when asked only about support.
- Integration role: exported as `__kernel_getrandom` through the linker script and wrapper layer.
- Risks/study notes: fast path availability is hardware-dependent; fallback behavior intentionally preserves generic vDSO probing semantics.
