# Research: sources/bpf-next/arch/arm64/kernel/vdso/gen_vdso_offsets.sh

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/gen_vdso_offsets.sh`
Purpose: build-time helper that turns `nm` output for `VDSO_*` symbols into C preprocessor `#define vdso_offset_*` lines. It is intentionally separate from the Makefile to avoid Kbuild rebuild churn. Dependencies are shell, `sed`, and a specific `nm` line format. Risk: any change to symbol naming or `nm` output format breaks generated offsets.
