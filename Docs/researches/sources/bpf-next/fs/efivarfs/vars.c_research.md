# Research: sources/bpf-next/fs/efivarfs/vars.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/vars.c`
- Purpose: firmware-facing EFI variable enumeration, validation, read/write/delete helpers, and “removable” policy whitelist.
- Important symbols: validator table `variable_validate[]`, `efivar_validate()`, `efivar_variable_is_removable()`, `efivar_get_utf8name()`, `efivar_init()`, `efivar_entry_{size,get,set_get_size,delete}()`.
- Dependencies/integration: wraps EFI runtime services under `efivar_lock()`. Filesystem code calls into this file for all real firmware operations and for policy decisions about mutability.
- Risks: validation logic is whitelist-oriented and format-based, not semantic for all variables. Duplicate-variable firmware bugs are detected during enumeration and force early termination. `set_get_size()` is intentionally atomic across set/get under one lock because firmware may append, overwrite, or delete.
- Study notes: the validation table doubles as a removability whitelist. Pattern matching supports terminal `*`, and several validators enforce structure for boot options, device paths, boot order arrays, and ASCII strings.
