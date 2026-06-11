# Research: sources/bpf-next/arch/powerpc/boot/crt0.S

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/crt0.S`
Boot-wrapper startup assembly for PPC32 and PPC64. It establishes the entry descriptor, computes runtime-vs-link addresses, applies self-relocations for PIE-style images by scanning the dynamic section, flushes icache over text, clears BSS, optionally switches to a platform stack, calls `platform_init`, and jumps into `start`; the PPC64 half also provides a `prom` trampoline that preserves register/MSR state across firmware calls.

Dependencies are linker-defined symbols (`__dynamic_start`, `__rela_dyn_start`, `_start`, `_etext`, `__bss_start`, `_end`) and PPC ABI conventions. Integration role: first executable code in the boot wrapper, enabling self-relocation and a usable runtime before C code runs. Risks/study points: relocation parsing is handwritten for both ELF32 and ELF64; firmware-return/endian/MSR handling on PPC64 is delicate and ABI-critical.
