# Research: sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso32_offsets.sh

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso32_offsets.sh`
- Purpose: extracts `VDSO_*` symbol offsets from the built 32-bit vDSO and emits C preprocessor defines.
- Important symbols/config: sed transforms `nm` output into `#define vdso32_offset_<sym> 0x<addr>`.
- Integration/risk/study notes: invoked by the vDSO Makefile; offset stability matters to kernel-side consumers of embedded blobs. The script is intentionally separate because doing this inline in Kbuild caused rebuild churn.
