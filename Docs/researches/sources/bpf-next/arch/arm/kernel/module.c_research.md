# Research: sources/bpf-next/arch/arm/kernel/module.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/module.c`
- Purpose: ARM module loader relocation/finalization backend.
- Important symbols/config: `module_init_section()`/`module_exit_section()`, core relocator `apply_relocate()`, section lookup `find_mod_section()`, `module_finalize()`, unwind cleanup helpers.
- Dependencies: ELF32 relocations/symbols, module PLT support, ARM/Thumb opcode translation helpers, optional group relocations, unwind table registration, PV/SMP alternative fixups.
- Integration role: applies architecture-specific relocations into module text/data, routes out-of-range calls through module PLTs, installs unwind tables, patches `.pv_table` and `.alt.smp.init`.
- Risks: many relocation cases are hand-decoded; unsupported interworking is rejected; range failures return `-ENOEXEC`; Thumb and ARM encodings are maintained separately.
- Study notes: group relocation support implements psABI partitioning logic to reconstruct large PC-relative displacements without literal pools.
