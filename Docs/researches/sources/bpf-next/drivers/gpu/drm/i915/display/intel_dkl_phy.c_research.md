# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.c`
- Purpose: serialized accessor layer for Dekel PHY registers, which require programming a HIP index register before touching the banked MMIO register.
- Important details: `intel_dkl_phy_init()` initializes `display->dkl.phy_lock`; all read/write/rmw/posting-read helpers take that spinlock, call `dkl_phy_set_hip_idx()`, and then use `intel_de_*()` on `DKL_REG_MMIO(reg)`. Risks/study notes: bank selection and data access are inseparable, so callers should not bypass these helpers; invalid TC-port decoding only warns and returns, and lock-based serialization implies register access ordering is a correctness requirement.
