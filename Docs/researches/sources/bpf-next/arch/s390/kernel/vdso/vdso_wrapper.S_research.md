# Research: sources/bpf-next/arch/s390/kernel/vdso/vdso_wrapper.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_wrapper.S`
- Embeds the built `vdso.so` binary into the kernel image using `.incbin`.
- Defines page-aligned `vdso_start`/`vdso_end` symbols in data.
- Integration role: runtime `vdso.c` maps pages from this embedded blob.
- Risks/study notes: build dependency in the Makefile is necessary because `incbin` is opaque to normal dependency tracking.
