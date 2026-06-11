# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_44x.S

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_44x.S`
- Purpose: low-level setup routines for 44x-family Book-E CPUs.
- Important symbols: per-CPU entry points `__setup_cpu_440ep*`, `__setup_cpu_440grx`, `__setup_cpu_460*`, shared helpers `__init_fpu_44x` and `__plb_disable_wrp`.
- Dependencies: `cpu_spec.cpu_setup` pointers in 44x spec tables, SPR/DCR definitions like `SPRN_CCR0` and `DCRN_PLB4A0_ACR`, plus external `__fixup_440A_mcheck`.
- Integration role: toggles CPU-local facilities early: clears `CCR0` DAPUIB to enable the FPU/APU path and disables PLB write pipelining for DDR errata on affected parts.
- Risks/study notes: behavior is highly SoC/errata-specific; setup sequences preserve LR manually and assume the caller passes the expected ABI/context.
