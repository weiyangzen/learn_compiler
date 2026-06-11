# Research: sources/bpf-next/arch/riscv/include/asm/alternative.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/alternative.h`
Provides the C-side interface for RISC-V alternatives patching when `CONFIG_RISCV_ALTERNATIVE` is enabled: boot/module/early-boot application entry points, `struct alt_entry`, and vendor/cpufeature patch callbacks. Key integration points are `alternative-macros.h`, `hwcap.h`, and `patch_id` packing helpers; main risk is that `old_offset`/`alt_offset` are relative encodings, so offset fixing and stage ordering must stay consistent across loaders, modules, and early boot.
