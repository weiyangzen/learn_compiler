# Research: sources/bpf-next/arch/powerpc/platforms/powernv/eeh-powernv.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/eeh-powernv.c`
- Purpose: PowerNV-specific EEH implementation covering device probe, PE state management, resets, OPAL event handling, config-space gating, diagnostics, and optional debugfs error injection.
- Important symbols/config: `pnv_eeh_ops`, `pnv_eeh_post_init()`, `pnv_eeh_probe()`, `pnv_eeh_get_state()`, `pnv_eeh_reset()`, `pnv_eeh_next_error()`, and config blockers via `pnv_eeh_cfg_blocked()`; debugfs support is under `CONFIG_DEBUG_FS`.
- Dependencies/integration: tightly coupled to OPAL PCI EEH APIs, EEH core (`eeh_*`), PowerNV PHB/IOA structures, PCI config accessors, hotplug/reset helpers, hose list traversal, and device-tree reset properties.
- Risks/study notes: this file mixes firmware-driven and software-driven recovery, with many platform-specific exceptions: Broadcom config restrictions, P7IOC special handling, VF-specific FLR, compound PE support, and early log dumping before EEH core unfreezes paths. The most important study path is `pnv_eeh_next_error()` because it shows how firmware error reports become EEH core actions.
