# Research: sources/bpf-next/kernel/static_call_inline.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/static_call_inline.c`
- Purpose: runtime initialization, sorting, patching, module fixup, reservation checks, and selftest support for inline static calls.
- Important symbols: linker section bounds `__start/__stop_static_call_sites` and `...tramp_key`; `static_call_initialized`; `__static_call_update()`; `__static_call_init()`; module notifier; `static_call_text_reserved()`; `static_call_force_reinit()`.
- Dependencies/config: depends on arch patch primitive `arch_static_call_transform()`, kernel/module text section helpers, CPU hotplug read lock, and optional `CONFIG_MODULES` / `CONFIG_STATIC_CALL_SELFTEST`.
- Integration role: converts relocation-like metadata into live patched call instructions and keeps module-origin callsites attached to `struct static_call_key`.
- Risks: module add/remove path is delicate; failure during `__static_call_init()` can leave partially converted key metadata; init-only callsites are tracked with embedded flags; patching rejects non-text addresses and warns on impossible built-in cases.
- Study notes: the key/site encoding stores relative offsets plus flag bits; vmlinux stores site pointer directly in `key->type`, while modules get heap `struct static_call_mod` lists.
