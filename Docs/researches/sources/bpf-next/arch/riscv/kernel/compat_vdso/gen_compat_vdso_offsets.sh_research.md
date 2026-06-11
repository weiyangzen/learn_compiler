# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/gen_compat_vdso_offsets.sh

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/gen_compat_vdso_offsets.sh`
- Purpose: converts `nm` output from the compat VDSO debug image into C preprocessor `#define compat__vdso_*_offset` lines.
- Important symbols/config: sed pattern matching `__vdso_*`.
- Dependencies: `nm`, POSIX shell, stable symbol naming in the built `.so`.
- Integration role: generates offsets header consumed by kernel code that patches/maps compat VDSO symbols.
- Risks: parser is format-sensitive; unexpected `nm` output or symbol naming changes break generation.
- Study notes: leading zeros are normalized into hex constants with a `compat` prefix.
