# Research: sources/bpf-next/arch/riscv/kernel/vdso/gen_vdso_offsets.sh

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/gen_vdso_offsets.sh`
Shell helper that converts `nm` output into preprocessor `#define __vdso_*_offset` lines, optionally suffixing names for CFI builds. It uses a strict sed pattern over symbol lines.

Integration role is build tooling for generated offsets headers. Risk is regex brittleness if `nm` output format changes.
