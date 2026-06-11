# Research: sources/bpf-next/arch/x86/kernel/quirks.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/quirks.c`
- Purpose: platform and chipset workarounds spanning IRQ balancing, HPET force-enable/restore, NUMA node correction, scrub-control errata, RAS capability quirks, and Apple-machine detection.
- Important symbols/config: many PCI fixup callbacks, `force_hpet_address`, `force_hpet_resume()`, `quirk_amd_nb_node()`, `amd_disable_seq_and_redirect_scrub()`, `early_platform_quirks()`, exported `x86_apple_machine`. Large `CONFIG_*` surface around PCI/HPET/NUMA/SMP.
- Dependencies/integration: driven almost entirely by PCI fixup macros and DMI, and feeds global HPET/IRQ/NUMA/MCE policy used elsewhere.
- Risks: many quirks write undocumented chipset registers. Several are guarded by `hpet_force_user`, but not all. Resume handling depends on cached device/base state remaining valid.
- Study notes: read this as a catalog of one-off hardware policy overrides; the HPET block is the densest and most stateful part.
