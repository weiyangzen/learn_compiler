# Research: sources/bpf-next/arch/x86/xen/Makefile

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/Makefile`
- Purpose: build manifest for x86 Xen support objects.
- Important configuration mapping: always-built core pieces include `enlighten.o`, `mmu.o`, `time.o`, `grant-table.o`, `suspend.o`; mode-specific objects are selected by `CONFIG_XEN_PV`, `CONFIG_XEN_PVHVM`, `CONFIG_XEN_PVH`, `CONFIG_XEN_DOM0`, `CONFIG_SMP`, `CONFIG_XEN_DEBUG_FS`, `CONFIG_XEN_EFI`.
- Build details: removes `-pg` from some low-level files when function tracing is enabled and disables stack protector for very early PV boot objects (`enlighten_pv.o`, `mmu_pv.o`).
- Integration role: this file is the quickest map from Kconfig to implementation units.
- Risks: early boot code intentionally relaxes hardening/instrumentation requirements; that is necessary, but it makes those objects more sensitive to toolchain/build changes.
- Study notes: `xen-asm.o` only appears in PV builds, matching the custom trap path in `enlighten_pv.c`.
