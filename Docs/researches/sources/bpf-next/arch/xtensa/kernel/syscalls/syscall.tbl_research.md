# Research: sources/bpf-next/arch/xtensa/kernel/syscalls/syscall.tbl

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/syscalls/syscall.tbl`
- Purpose: authoritative Xtensa syscall-number mapping and dispatch entry list.
- Key symbols/config: format is `<nr> <abi> <name> <entry point>` with only `common` ABI here. Xtensa-specific entries include `xtensa_shmat`, `xtensa_fadvise64_64`, and `xtensa_rt_sigreturn`; many legacy `time32` and reserved gaps are preserved.
- Dependencies/integration: consumed by the generation scripts to produce both user-visible syscall numbers and the kernel syscall dispatch table.
- Risks/study notes: this is ABI material; renumbering or reusing reserved slots would break binaries. The table mixes historical, time32, and time64 entries, so review of compat behavior must start here.
