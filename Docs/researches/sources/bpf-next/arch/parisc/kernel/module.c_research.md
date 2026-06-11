# Research: sources/bpf-next/arch/parisc/kernel/module.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/module.c`
- Purpose: PA-RISC module loader backend: relocation application, GOT/function-descriptor/stub allocation, unwind-table registration, and post-load alternative/ftrace patching.
- Important symbols/config: `module_frob_arch_sections()` counts needed GOTs, function descriptors, and per-section stubs from relocation sections and reserves prepend space via `arch_mod_section_prepend()`; relocation encoding helpers (`reassemble_14/16a/17/21/22`, `lrsel`, `rrsel`, etc.) translate ELF relocation values into PA instruction fields; `get_stub()` emits 32-bit or 64-bit PLT-like branch veneers; `apply_relocate_add()` is the core relocator for both 32-bit and 64-bit; 64-bit paths also use `get_got()` and `get_fdesc()`.
- Dependencies: depends on ELF relocation types specific to PA-RISC, module memory layout (`me->mem[MOD_TEXT]`), unwind infrastructure, alternatives, and optionally dynamic ftrace relocation of `FTRACE_CALLSITE_SECTION`.
- Integration role: this file is the ABI-critical bridge between ELF module objects and executable in-kernel code/data. It handles PA-RISC-specific calling conventions, PC-relative reach limits, GOT/OPD needs, and unwind metadata registration.
- Risks/study notes: comments explicitly note intentionally non-ABI-correct `SEGREL32` handling for unwind use; relocation reach is strictly checked with `CHECK_RELOC()` and can fail module load; stub placement is per-section to reduce branch distance; 64-bit code distinguishes local direct branches, millicode (`"$$"` symbols), and GOT-based external calls; `module_finalize()` compacts symbol tables by dropping local `.L*` symbols and patches `.altinstructions` after relocation.
