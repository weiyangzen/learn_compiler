# Research: sources/bpf-next/include/linux/sprintf.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/sprintf.h`
- Purpose / key symbols / deps: declarations for kernel printf/scanf formatting APIs: `sprintf`, `snprintf`, `scnprintf`, `vs*`, `kasprintf`, `kvasprintf_const`, `sscanf`, plus pointer-hash control and Rust formatter hook `%pA`. Uses `__printf/__scanf` attributes and `gfp_t`.
- Integration / risks / study notes: this is declaration-only, but the notable integration point is kernel-specific pointer hashing (`no_hash_pointers`, `hash_pointers_finalize`) and allocator-backed string formatting with GFP context. Risk centers on size-handling differences (`snprintf` vs `scnprintf`) and exposing unhashed pointers if policy is changed.
