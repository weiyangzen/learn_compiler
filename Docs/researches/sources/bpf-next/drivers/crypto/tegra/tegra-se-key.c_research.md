# Research: sources/bpf-next/drivers/crypto/tegra/tegra-se-key.c

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-key.c`
- Purpose: shared Tegra SE keyslot allocator/inserter/invalidator.
- Important symbols:
  - Global slot state: `tegra_se_keyslots`, `SE_KEY_RSVD_MASK`, `SE_KEY_VALID_MASK`, guarded by `kslt_lock`.
  - Core helpers: `tegra_keyslot_alloc()`, `tegra_keyslot_free()`, `tegra_key_insert()`, `tegra_key_submit()`, `tegra_key_submit_reserved()`, `tegra_key_invalidate*()`.
  - Command builder: `tegra_key_prep_ins_cmd()`.
- Dependencies: host1x command submission, the manifest callback in `struct tegra_se`, and AES-sized zero buffers for invalidation overwrite.
- Integration role: centralizes keyslot programming for both AES-family and HMAC-family drivers; request paths fall back to reserved slots when persistent slot allocation fails.
- Risks visible here:
  - Keyslot bookkeeping is global static state, not per-device; if multiple SE instances exist, this couples their slot allocation.
  - `tegra_key_invalidate_reserved()` overwrites but does not free reserved slots by design; callers must distinguish reserved vs allocated slots correctly.
  - `tegra_key_submit()` reuses an existing nonzero `keyid` if it still appears allocated; stale ownership assumptions would silently overwrite a slot.
- Study notes: the manifest callback is the policy hook: AES-side and hash-side drivers install different `se->manifest` implementations before using this helper layer.
