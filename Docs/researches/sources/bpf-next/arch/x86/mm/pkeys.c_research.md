# Research: sources/bpf-next/arch/x86/mm/pkeys.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pkeys.c`
Purpose: x86 Memory Protection Keys management for execute-only mappings, default PKRU state, and debugfs/cmdline control of initial PKRU.

Important symbols/configuration:
- `__execute_only_pkey(struct mm_struct *mm)`: lazily allocates/installs an execute-only pkey and updates PKRU to disable data access.
- `__arch_override_mprotect_pkey()`: arch policy hook for plain `mprotect`, auto-selecting execute-only pkey or reverting to default pkey.
- `init_pkru_value`: initial exec-time PKRU mask, default-denying pkeys 1..15.
- Debugfs file `init_pkru` with `init_pkru_read_file()` / `init_pkru_write_file()`.
- Boot parameter `init_pkru=` via `setup_init_pkru()`.

Dependencies:
- pkey allocation/accounting helpers: `mm_pkey_alloc()`, `mm_set_pkey_free()`, `vma_pkey()`.
- PKRU helpers: `read_pkru()`, `arch_set_user_pkey_access()`, `__pkru_allows_read()`.
- `CONFIG_X86_FEATURE_OSPKE` gate for exposing debugfs control.

Integration role:
- Implements arch-specific pkey policy layered under generic mmap/mprotect behavior.

Risks:
- Execute-only support can silently fall back by returning `-1` if pkey allocation or PKRU programming fails.
- Debugfs writer blocks “insane” values only for pkey 0 access-disable bits; other disruptive PKRU combinations remain allowed.

Study notes:
- The distinction between “mapping has execute-only pkey” and “PKRU currently denies access for that pkey” matters; both are managed here.
