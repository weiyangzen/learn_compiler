# Research: sources/bpf-next/arch/mips/include/asm/mach-malta/kernel-entry-init.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-malta/kernel-entry-init.h`
Purpose: Malta early assembly support for EVA boot. `platform_eva_init`, `kernel_entry_setup`, and `smp_slave_setup` reprogram segment controls when booted in legacy mode and abort via YAMON if required features are missing, integrating the board firmware ABI with an EVA-enabled kernel. Risks/study: this is firmware-aware assembly with hardcoded YAMON entry points and feature tests.
