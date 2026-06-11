# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds_types.h

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds_types.h`
Purpose: shared data model for workaround entries and lists.

Important symbols/configuration:
- `struct i915_wa` stores either `i915_reg_t` or `i915_mcr_reg_t`, plus `clr`, `set`, `read`, and bitfields `masked_reg` / `is_mcr`.
- `struct i915_wa_list` holds owner metadata (`gt`, `name`, `engine_name`) and dynamic array state (`list`, `count`, `wa_count`).

Dependencies:
- Includes `linux/types.h` and `i915_reg_defs.h`; forward-declares `intel_gt`.

Integration role:
- Core ABI between WA construction, application, whitelist emission, and verification code.

Risks:
- `count` vs `wa_count` distinction matters: `wa_count` counts logical additions before merges, `count` counts unique final entries. Misreading logs can be misleading.
- Union plus `is_mcr` requires disciplined access; wrong flag handling would read/write the wrong register namespace.

Study notes:
- `read` is the verification mask, not the read-modify-write mask in all cases; some entries deliberately set it to zero to skip validation.
