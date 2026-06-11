# Research: sources/bpf-next/drivers/net/ipa/reg.h

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg.h`
- Purpose: generic register-description framework used by versioned IPA/GSI register tables.
- Important symbols: `struct reg`, `struct regs`, and macros `REG`, `REG_STRIDE`, `REG_FIELDS`, `REG_STRIDE_FIELDS` for declaring descriptors; helpers `reg()`, `reg_fmask()`, `reg_bit()`, `reg_encode()`, `reg_decode()`, `reg_offset()`, `reg_n_offset()`.
- Dependencies/integration: all versioned `ipa_reg-*.c` and `gsi_reg-*.c` build static `struct reg` objects and export `const struct regs ...`. Runtime code uses these helpers to stay version-agnostic.
- Risks: enum ordering in the unseen register-id headers must exactly match `reg_array[]` indexes. `reg_bit()` assumes field masks for bit helpers are power-of-two; multi-bit masks will WARN and return 0.
- Study notes: this abstraction is the key to understanding later version files; stride-aware descriptors let one logical register id represent per-endpoint/per-channel instances.
