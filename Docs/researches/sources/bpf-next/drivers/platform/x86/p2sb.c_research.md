# Research: sources/bpf-next/drivers/platform/x86/p2sb.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/p2sb.c`
- Purpose: provides `p2sb_bar()` so other x86 code can obtain BAR0 resources for hidden Intel P2SB devices, even when BIOS hides them from normal PCI enumeration.
- Important symbols/configuration: `P2SBC`/`P2SBC_HIDE` control hiding; `p2sb_cpu_ids[]` remaps devfn for Goldmont; `p2sb_resources[8]` caches per-function BAR0 resources; `fs_initcall_sync(p2sb_fs_init)` pre-caches resources early.
- Dependencies/integration: depends on PCI core scanning/removal helpers, CPU matching, and exports `p2sb_bar()` via `EXPORT_SYMBOL_GPL`. It is infrastructure for other drivers, not a standalone platform device.
- Risks: cache is global and keyed by `bus->dev.id` plus function number; only BAR0 is preserved; if BIOS leaves P2SB visible, reads bypass cache and depend on the live PCI device; hidden-device scan must carefully serialize with PCI rescan/remove, hence the explicit lock.
- Study notes: the core flow is `p2sb_cache_resources()` at init, then `p2sb_bar()` choosing cached or live reads depending on `p2sb_hidden_by_bios`.
