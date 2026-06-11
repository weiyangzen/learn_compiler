# Research: sources/bpf-next/drivers/firmware/efi/capsule.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/capsule.c`
- Purpose: core EFI capsule submission logic, including capability checks, scatter-gather descriptor construction, pending-state tracking, and reboot coordination.
- Important symbols: `efi_capsule_supported()`, `efi_capsule_update()`, `efi_capsule_update_locked()`, `efi_capsule_pending()`, `capsule_mutex`, `stop_capsules`, `efi_reset_type`.
- Dependencies: EFI runtime `query_capsule_caps` and `update_capsule`, page allocator, arch cache-flush hook `efi_capsule_flush_cache_range()` on ARM/arm64, reboot notifier.
- Integration role: shared backend for capsule loader and any in-kernel callers; enforces supported flags and reset-type consistency across pending capsules.
- Risks: pending/reset state is intentionally serialized but `efi_capsule_pending()` alone is racy for general callers; only reboot-time usage is described as safe. SG descriptor construction assumes caller-provided physical page list stays valid after success.
