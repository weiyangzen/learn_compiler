# Research: sources/bpf-next/arch/nios2/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/Makefile`
- Purpose/integration: Nios II arch make rules, default config, compiler flags, boot targets, install target, and arch help text.
- Key symbols/deps: `KBUILD_DEFCONFIG := 3c120_defconfig`, architecture-specific `-march`/feature flags, `LIBGCC` injection, `KBUILD_IMAGE := arch/nios2/boot/vmImage`, and explicit `vmImage`/`zImage` recipes via the boot subdir.
- Study notes: hardware multiply/divide/BMX/CDX/FPU support is translated directly into compiler flags from Kconfig.
