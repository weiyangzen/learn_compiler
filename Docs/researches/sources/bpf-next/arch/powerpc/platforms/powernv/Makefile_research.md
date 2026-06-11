# Research: sources/bpf-next/arch/powerpc/platforms/powernv/Makefile

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/Makefile`
- Purpose: Build manifest for PowerNV platform objects plus KASAN exclusions for real-mode-sensitive code.
- Important symbols/config: unconditional OPAL/platform objects in `obj-y`; conditional objects gated by `CONFIG_SMP`, `CONFIG_PCI`, `CONFIG_EEH`, `CONFIG_OPAL_PRD`, `CONFIG_PPC_MEMTRACE`, `CONFIG_OCXL_BASE`, `CONFIG_PPC_SECURE_BOOT`, etc.
- Dependencies/integration: exposes the platform composition: setup/idle/OPAL core are always present, while EEH, OCXL, VAS, PCI IODA, secure variables, and memtrace are optional modules of the same platform layer.
- Risks/study notes: the explicit `KASAN_SANITIZE_*.o := n` entries signal code paths that run in real mode or otherwise violate KASAN assumptions. This file is a useful checklist for which source files matter under a given config.
