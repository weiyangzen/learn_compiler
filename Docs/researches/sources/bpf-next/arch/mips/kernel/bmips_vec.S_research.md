# Research: sources/bpf-next/arch/mips/kernel/bmips_vec.S

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/bmips_vec.S`
- Purpose: BMIPS reset/NMI/SMP startup vectors and warm restart handling.
- Important symbols: `bmips_smp_movevec`, `bmips_reset_nmi_vec`, `bmips_smp_entry`, `bmips_secondary_reentry`, `bmips_smp_int_vec`, `bmips_enable_xks01`.
- Dependencies/integration: interfaces with BMIPS-specific reset behavior, relocation registers, `start_secondary`, wired TLB setup, and optional `bmips_5xxx_init`.
- Risks/study notes: code distinguishes NMI, soft reset, warm boot, and SMP boot through fragile CP0 state; incorrect platform assumptions here would strand secondary CPUs very early.
