# Research: sources/bpf-next/arch/loongarch/vdso/Makefile

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/vdso/Makefile`
- Purpose: VDSO build pipeline for LoongArch.
- Important configuration: defines VDSO object set, shared C/A flags, linker flags, generated `include/generated/vdso-offsets.h`, and final `vdso.so`/`vdso.o` targets. Pulls in generic `lib/vdso/Makefile.include`.
- Dependencies/integration: filters kernel build flags into a VDSO-safe subset, optionally injects generated headers for time/getrandom implementations, and runs a post-link VDSO checker.
- Risks: VDSO build is sensitive to compiler flags and ABI mode; this file explicitly disables stack protector/jump tables and preserves architecture ABI flags.
- Study notes: `gen_vdso_offsets.sh` plus `NM` is the mechanism for exporting symbol offsets to the kernel.
