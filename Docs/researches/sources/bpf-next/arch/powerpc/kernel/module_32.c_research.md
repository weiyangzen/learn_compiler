# Research: sources/bpf-next/arch/powerpc/kernel/module_32.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/module_32.c`
- Purpose: 32-bit PowerPC module loader relocation support, mainly sizing/creating `.plt` trampolines and applying ELF32 `RELA` relocations.
- Important symbols/config: `count_relocs()`, `get_plt_size()`, `module_frob_arch_sections()`, `do_plt_call()`, `apply_relocate_add()`. `CONFIG_DYNAMIC_FTRACE` reserves extra PLT space and adds `module_finalize_ftrace()` / `module_trampoline_target()`.
- Dependencies: ELF relocation types/macros (`R_PPC_REL24`, `R_PPC_ADDR16_*`), PowerPC instruction encoders (`PPC_RAW_*`), `patch_instruction()`, module section metadata, `sort()`.
- Integration role: runs during module load to locate `.plt` / `.init.plt`, resize them from relocation demand, patch branch/call sites, and create reusable out-of-range call trampolines.
- Risks: correctness depends on relocation arrays being sorted before dedup-counting; REL24 range checks are manual; PLT reuse depends on matching only the synthesized `lis`/`addi` pair; unknown relocation types hard-fail module load.
- Study notes: follow the load path `module_frob_arch_sections()` -> `get_plt_size()` -> `apply_relocate_add()`. Ftrace trampolines are just pre-created PLT entries using the same mechanism.
