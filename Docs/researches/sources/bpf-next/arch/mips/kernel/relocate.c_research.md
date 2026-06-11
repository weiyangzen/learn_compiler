# Research: sources/bpf-next/arch/mips/kernel/relocate.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/relocate.c`
Purpose: Boot-time kernel relocation/KASLR implementation, including REL relocation application, exception table relocation, FDT movement, and panic-time relocation reporting.

Important symbols/configuration: `relocate_kernel`, `do_relocations`, `reloc_handler`, `apply_r_mips_*_rel`, `determine_relocation_address`, `__kaslr_offset`, weak platform hooks `plat_post_relocation`, `plat_fdt_relocated`, `plat_get_fdt`. `CONFIG_RANDOMIZE_BASE` enables random offset selection.

Dependencies/integration: Consumes a post-link relocation table (`_relocation_start/_end`), exception table symbols, FDT scanning, memblock-reserved built image layout, panic notifier chain, and architecture cache sync (`synci` loop).

Risks: Only specific relocation types are handled; `R_MIPS_26` overflow/alignment is error-prone; relocating FDT versus built-in/appended/bootloader DTBs is subtle; inline LLVM `$gp` workaround highlights compiler sensitivity.

Study notes: The relocation flow is copy kernel -> patch relocations -> sync I-cache -> relocate ex_table -> copy `.bss` state -> switch current thread pointer -> jump new `start_kernel`.
