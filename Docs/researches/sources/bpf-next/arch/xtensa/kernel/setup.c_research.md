# Research: sources/bpf-next/arch/xtensa/kernel/setup.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/setup.c`
- Purpose: early Xtensa architecture bring-up, boot parameter parsing, memory reservation, CPU topology registration, and reboot/poweroff helpers.
- Key symbols/config: `parse_bootparam()` walks `bp_tag_t` tags via linker-collected `.taglist`; `init_arch()` sequences `early_trap_init()`, `init_mmu()`, `kasan_early_init()`, DT parsing, and `platform_init()`; `setup_arch()` reserves kernel/initrd/vector regions and finishes paging/zones setup. `CONFIG_USE_OF`, `CONFIG_PARSE_BOOTPARAM`, `CONFIG_XIP_KERNEL`, `CONFIG_VECTORS_ADDR`, `CONFIG_SMP`, and KASAN options heavily reshape flow.
- Dependencies/integration: depends on memblock, devicetree scanning, platform hooks, linker symbols for vectors/text ranges, SMP init, and MMU/TLB helpers. `topology_init()` registers per-CPU `struct cpu`, and `/proc/cpuinfo` output is implemented here under `CONFIG_PROC_FS`.
- Risks/study notes: many reserved ranges are architecture/linker-symbol sensitive; wrong `__pa/__va` handling or boot tags can silently corrupt early boot. `cpu_reset()` contains delicate MMU-v3 temporary mapping/inline asm logic and is one of the highest-risk low-level paths in this subset.
