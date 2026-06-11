# Research: sources/bpf-next/arch/s390/boot/stackprotector.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/stackprotector.c`
- Purpose: boot wrapper for shared stack protector setup with boot-specific log prefix.
- Important symbols/configuration: `boot_fmt("stackprot: ...")`, includes `../kernel/stackprotector.c`.
- Dependencies/integration: invoked from `startup.c` via `stack_protector_apply_early(text_lma)`.
- Risks/study notes: all substantive canary setup logic lives in included kernel file.
