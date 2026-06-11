# Research: sources/bpf-next/arch/arm64/tools/syscall_32.tbl

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/syscall_32.tbl`
- Purpose: declarative syscall number table for AArch32 compat syscalls on arm64.
- Key symbols/config: columns are number, ABI class, name, native entry point, optional compat entry point; comments preserve holes/reserved numbers.
- Dependencies/integration: consumed by syscall-table generation tooling elsewhere in the kernel build.
- Risks: numbering/order stability matters for userspace ABI; mismatched compat handlers are easy regression points.
- Study notes: entries distinguish reused native handlers from explicit `compat_sys_*` shims.
