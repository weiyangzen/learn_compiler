# Research: sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso64_offsets.sh

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso64_offsets.sh`
- Purpose: 64-bit twin of the 32-bit offset generator.
- Important symbols/config: emits `vdso64_offset_*` defines from `nm` output using the same sed pattern.
- Integration/risk/study notes: build-only tooling, but it codifies the symbol naming convention the linker scripts must maintain.
