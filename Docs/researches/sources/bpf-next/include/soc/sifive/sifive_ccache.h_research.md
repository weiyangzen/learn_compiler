# Research: sources/bpf-next/include/soc/sifive/sifive_ccache.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/sifive/sifive_ccache.h`
- Purpose: notifier registration API for SiFive composable cache controller error reporting.
- Important symbols: `register_sifive_ccache_error_notifier`, `unregister_sifive_ccache_error_notifier`, and error type constants `SIFIVE_CCACHE_ERR_TYPE_CE/UE`.
- Dependencies: requires `struct notifier_block` visibility from includers.
- Integration role: lets other subsystems subscribe to cache correctable/uncorrectable error events.
- Risks: extern-only interface with no compile-time guard here; users must ensure provider availability elsewhere.
- Study notes: the interface is intentionally narrow and event-driven.
