# Research: sources/bpf-next/arch/loongarch/vdso/gen_vdso_offsets.sh

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/vdso/gen_vdso_offsets.sh`
- Purpose: post-processes `nm` output from the built VDSO into C preprocessor `#define` offsets for `VDSO_*` symbols.
- Important symbols/config: `sed` script normalizes leading zeros and emits `#define vdso_offset_<name> 0x<addr>`.
- Dependencies/integration: invoked by the VDSO Makefile to generate `include/generated/vdso-offsets.h`.
- Risks/study notes: relies on symbol naming convention `VDSO_*` and exact `nm` output format; simple but build-critical if symbol names or tool output change.
