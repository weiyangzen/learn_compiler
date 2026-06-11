# Research: sources/bpf-next/arch/mips/kernel/pm-cps.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/pm-cps.c`
Purpose: Implements CPS non-coherent idle / clock-gated / power-gated state entry for MIPS CPS systems, including runtime generation of entry code with `uasm`.

Important symbols/configuration: `cps_pm_enter_state`, `cps_gen_entry_code`, `cps_gen_cache_routine`, `cps_gen_flush_fsb`, per-CPU `nc_asm_enter`, `ready_count`, `pm_barrier`, `cps_cpu_state`, and `state_support`. `arch_initcall(cps_pm_init)` sets supported states.

Dependencies/integration: Depends on CM/CPC presence, CPS SMP boot config tables, non-coherent mappings (`kmap_noncoherent`), `cpu_coherent_mask`, CPU PM restore entry, and `uasm` instruction emission helpers. Uses cpuhotplug to generate per-core entry stubs when CPUs come online.

Risks: Generated assembly is stateful and architecture-revision-sensitive; coupled VPE coordination is barrier-heavy and failure-prone; power-gated path hard-hangs on unexpected return; cache/FSB workaround logic is CPU-revision specific.

Study notes: The central design choice is generating non-coherent transition code at runtime so no compiler-emitted stray memory accesses can break the coherence transition window.
