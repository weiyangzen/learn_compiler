# Research: sources/bpf-next/arch/arm/include/asm/kexec.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kexec.h`
Purpose: ARM kexec public arch definitions. Important symbols are memory/control limits, `KEXEC_ARM_*_OFFSET`, `struct kimage_arch { kernel_r2; }`, `crash_setup_regs()`, and identity-map-aware PFN/phys translation helpers. Depends on `pt_regs`, memcpy, and idmap offset globals; this governs both normal and crash-kernel handoff on ARM. Risks/study: boot-physical translation is not identity on all systems, so the helper conversions are important.
