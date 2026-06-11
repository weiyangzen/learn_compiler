# Research: sources/bpf-next/arch/loongarch/kernel/head.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/head.S`
Purpose: earliest kernel entry and SMP secondary entry. Important symbols are `kernel_entry` and `smpboot_entry`; `kernel_entry` sets address windows/modes, clears `.bss`, saves firmware args, initializes per-CPU base state and boot stack, optionally relocates/KASLR-jumps, then reaches `start_kernel`. Dependencies are boot-time assembly macros, EFI header glue under `CONFIG_EFI_STUB`, relocatable/KASAN configs, and thread stack layout constants. Integration role: architectural reset vector target and post-firmware bootstrap sequence. Risks/study notes: BSS clearing, relocatable flow, and stack re-pointing after randomization are tightly ordered; secondary entry assumes board code already set stack and `tp`.
