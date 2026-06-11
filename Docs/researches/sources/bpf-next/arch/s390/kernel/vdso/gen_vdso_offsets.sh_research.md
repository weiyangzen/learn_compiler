# Research: sources/bpf-next/arch/s390/kernel/vdso/gen_vdso_offsets.sh

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/gen_vdso_offsets.sh`
- Tiny helper script that turns `nm` output for `__kernel_*` vDSO symbols into `#define vdso_offset_*` constants.
- Uses a `sed` regexp to emit symbol offsets in sorted, deterministic form.
- Integration role: feeds `include/generated/vdso-offsets.h`, likely for kernel-side consumers needing offsets inside the vDSO blob.
- Risks/study notes: symbol-name convention is the contract; script simplicity means renaming exported vDSO symbols changes generated macros directly.
