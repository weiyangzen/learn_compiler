# Research: sources/bpf-next/arch/powerpc/kvm/booke.h

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/booke.h`
- Purpose: shared BookE KVM definitions for interrupt priority ordering, priority masks, public helper prototypes, and the host/guest debug/interrupt interface.
- Important symbols: `BOOKE_IRQPRIO_*` constants define delivery order and are consumed by both C and assembly; `BOOKE_IRQMASK_EE` and `BOOKE_IRQMASK_CE` group pending exceptions by enabling MSR bit class; `enum int_class` classifies pending interrupt doorbells.
- Integration role: used as the contract between `booke.c`, `booke_emulate.c`, and `booke_interrupts.S`; declares assembly helpers (`kvmppc_load_guest_spe`, `kvmppc_save_guest_spe`) and core exit/SPR helpers.
- Dependencies/configuration: feature-conditioned priority numbering for SPE and AltiVec means the effective table shape depends on kernel config; includes KVM and PowerPC switch/debug definitions.
- Risks: priority indices are ABI-like within this subarch because assembly tables and C arrays assume the same numbering; duplicate extern declarations for some emulation helpers are visible and harmless but signal header drift.
- Study notes: this header is the lookup table for understanding BookE exception flow. Keep it open while reading the C and assembly files because many switch statements and tables use only the numeric priority constants.
