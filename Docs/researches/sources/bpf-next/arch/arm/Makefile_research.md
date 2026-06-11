# Research: sources/bpf-next/arch/arm/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/Makefile`
- Purpose: ARM architecture build policy for the main kernel image: ABI flags, ISA/tuning flags, endianness, machine directory selection, boot image targets, and per-task stack protector preparation.
- Important symbols/config: `LDFLAGS_vmlinux`, `CFLAGS_ABI`, `CFLAGS_ISA`, `TEXT_OFFSET`, `machine-*` maps, `KBUILD_IMAGE`, and `stack_protector_prepare` logic extracting `TSK_STACK_CANARY` from generated offsets.
- Dependencies/integration: consumes Kconfig state such as `AEABI`, `THUMB2_KERNEL`, `MMU`, `CPU_*`, `XIP_KERNEL`, `STACKPROTECTOR_PER_TASK`; drives sub-builds in `arch/arm/boot`, `arch/arm/tools`, platform directories, and optionally `arch/arm/vdso`.
- Risks/study notes: build correctness depends on tightly-coupled compiler/linker flags and CPU selection; `TEXT_OFFSET` and machine directory mappings are boot-critical; the per-task stack protector path depends on generated offsets and compiler/plugin support.
