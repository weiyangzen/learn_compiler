# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.lds.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.lds.S`
- Purpose: compat wrapper around the common VDSO linker script.
- Important symbols/config: includes `../vdso/vdso.lds.S`.
- Dependencies: generic VDSO linker script logic.
- Integration role: lets the compat build reuse the standard section/export layout.
- Risks: compat-specific linker behavior must be expressed via preprocessor flags from the Makefile; this file itself contributes no policy.
- Study notes: `CPPFLAGS_compat_vdso.lds` defines `COMPAT_VDSO` in the Makefile, so the included script can branch on it.
