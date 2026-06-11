# Research: sources/bpf-next/arch/powerpc/kernel/setup_32.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/setup_32.c`
- Purpose: 32-bit early machine/boot setup, cache defaults, interrupt/emergency stack allocation, low-level patching, and platform init glue.
- Important symbols: `machine_init()` performs very-early relocation-safe setup, feature keys, early ioremap, device-tree parse, MMU init, and kdump trampoline setup; `ppc_setup_l2cr()` / `ppc_setup_l3cr()` parse boot args; `irqstack_early_init()`, `emergency_stack_init()`, and `exc_lvl_early_init()` allocate per-CPU stacks; `setup_power_save()` wires idle methods.
- Dependencies: feature fixups, early DT/MMU/ioremap code, memblock, platform `ppc_md`, and BookE/Book3S config splits.
- Integration role: supplies the 32-bit implementations called from `setup-common.c` through `setup.h`.
- Risks: early patching and MMU sequencing happen before normal kernel services are ready; stack allocation assumptions differ depending on `CONFIG_VMAP_STACK` and BookE exception levels; command-line L2/L3 cache controls directly program SPRs.
- Study notes: compared to `setup_64.c`, this file is much smaller because 32-bit lacks PACA-heavy boot flow and many 64-bit exception/MMU complexities.
