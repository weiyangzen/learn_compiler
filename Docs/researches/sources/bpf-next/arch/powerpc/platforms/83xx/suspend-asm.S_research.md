# Research: sources/bpf-next/arch/powerpc/platforms/83xx/suspend-asm.S

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/suspend-asm.S`
- Purpose/role: low-level MPC83xx deep-sleep entry/resume path; saves CPU/MMU/debug state, programs temporary BAT mappings, hands resume metadata to boot firmware via the first 8 bytes of RAM, then restores execution with `rfi`.
- Key symbols/deps: `mpc83xx_enter_deep_sleep`, `mpc83xx_deep_resume`, `mpc83xx_sleep_save_area`, the `SS_*` layout, BAT/HID/SPR accessors, `__flush_disable_L1`, `__inval_enable_L1`, `KERNELBASE`, `tophys()`, IMMR defaults and BAR resets.
- Risks/study notes: extremely hardware-coupled and ordering-sensitive; firmware contract on RAM[0..7] is implicit, HID2 accessor has a FIXME, and correctness depends on precise cache/TLB/MSR sequencing and SOC errata workarounds.
