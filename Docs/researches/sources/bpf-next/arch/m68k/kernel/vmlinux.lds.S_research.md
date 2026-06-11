# Research: sources/bpf-next/arch/m68k/kernel/vmlinux.lds.S

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/vmlinux.lds.S`
- Top-level linker script selector for m68k.
- Important configuration: MMU non-ColdFire builds define ELF `PHDRS` and include either `vmlinux-sun3.lds` or `vmlinux-std.lds`; otherwise include `vmlinux-nommu.lds`.
- Integration/risk/study notes: this is the high-level branch point for image layout; exact section placement lives in the included scripts, not shown here.
