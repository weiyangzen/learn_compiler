# Research: sources/bpf-next/drivers/firmware/efi/vars.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/vars.c`
Purpose: generic efivars registration/locking wrapper around a single active `struct efivars` backend. Important symbols are `__efivars`, `efivars_register()`, `efivars_unregister()`, `efivar_lock()`/`trylock()`/`unlock()`, `efivar_get_*`, `efivar_set_variable_locked()`, and `check_var_size()`. Dependencies: semaphore locking, notifier chain `efivar_ops_nh`, EFI variable store/query ops, and UCS-2 sizing. Integration role: common broker used by backends such as the TEE and GSMI drivers to install runtime variable operations. Risks/study notes: only one backend may be registered at a time; fallback store-size policy allows up to 64 KiB when query support is unavailable.
