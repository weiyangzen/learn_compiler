# Research: sources/bpf-next/include/drm/intel/reg_bits.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/reg_bits.h`
Compatibility wrapper layer over kernel bitfield helpers: fixed-width `REG_GENMASK*`, `REG_BIT*`, `REG_FIELD_PREP*`, `REG_FIELD_GET*`, `REG_FIELD_MAX`, plus masked-write helpers. It depends on `linux/bitfield.h` and `linux/bits.h`, and integrates as the canonical Intel register-field composition API; risk is intentional strictness, since bad masks, non-constexpr use, or out-of-range constant values are converted into build-time failures.
