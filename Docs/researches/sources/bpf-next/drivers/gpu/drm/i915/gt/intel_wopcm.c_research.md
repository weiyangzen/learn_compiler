# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_wopcm.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_wopcm.c`
- Purpose: computes and validates WOPCM partitioning for GuC/HuC firmware and reserved hardware context areas, including handling of pre-locked firmware-programmed registers.
- Important symbols/configuration: `intel_wopcm_init_early()`, `intel_wopcm_init()`, size constants for Gen9/Gen11/default WOPCM, reserved-region constants, hardware-restriction helpers like `gen9_check_dword_gap()` and `gen9_check_huc_fw_fits()`.
- Layout logic: early init chooses total WOPCM size based on generation. Full init derives `guc_wopcm_base` from HuC size plus reserved space, aligns it to `GUC_WOPCM_OFFSET_ALIGNMENT`, then assigns the remaining usable space to GuC after subtracting hardware-context reserve.
- Validation: `__check_layout()` verifies GuC/HuC fit, reserved areas, range overflow, and Gen9-specific rules. If WOPCM registers are already locked, the code trusts BIOS/IFWI programming and only validates against a possibly relaxed total size.
- Dependencies: GT/uc firmware upload sizes, uncore register access, generation/platform macros, GuC deprivilege checks, firmware-type string helpers.
- Integration role: prerequisite for later GuC/HuC firmware loading; determines the shadowed GuC-accessible WOPCM region that hardware and firmware will use.
- Risks: partition math is firmware-size and platform dependent; media GT platforms are explicitly expected to arrive with locked registers, and unlocked-register handling there is treated as an error.
- Study notes: the large comment block is the best map of region ordering. Trace `intel_wopcm_init()` from locked-register fast path to computed-layout path.
