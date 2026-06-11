# Research: sources/bpf-next/arch/arm/boot/bootp/kernel.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/bootp/kernel.S`
- Purpose: wraps `arch/arm/boot/zImage` as an in-image binary blob.
- Important symbols/config: `kernel_start`, `kernel_end`, and `.incbin "arch/arm/boot/zImage"`.
- Dependencies/integration: paired with `init.S`; the branch to `kernel_start` transfers into the normal zImage entry path after initrd tagging.
- Risks/study notes: it hardcodes the zImage path; this is packaging glue, not a relocator or validator.
