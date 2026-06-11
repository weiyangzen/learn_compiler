# Research: sources/bpf-next/arch/arm/include/asm/virt.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/virt.h`
Purpose: ARM virtualization-mode boot-state tracking and HYP-mode helpers. Key symbols/config: `BOOT_CPU_MODE_MISMATCH`, `__boot_cpu_mode`, `sync_boot_mode()`, `hyp_mode_check()`, `is_hyp_mode_available()`, `is_hyp_mode_mismatched()`, assembly HVC IDs, and `HVC_STUB_ERR`. Dependencies/integration: boot and virtualization code use this to validate bootloader CPU mode consistency and HYP availability. Risks/study notes: secondaries may write `__boot_cpu_mode` with caches off, hence explicit cache sync is required.
