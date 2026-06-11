# Research: sources/bpf-next/kernel/module/Kconfig

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/Kconfig`
- Purpose: configuration surface for kernel module support, including loading/unloading, versioning, signing, compression, debug instrumentation, namespace import enforcement, and module lookup optimizations.
- Important symbols/configs: top-level `MODULES`; debug knobs `MODULE_DEBUG`, `MODULE_STATS`, `MODULE_DEBUG_AUTOLOAD_DUPS`; lifecycle knobs `MODULE_UNLOAD`, `MODULE_FORCE_UNLOAD`; ABI/versioning knobs `MODVERSIONS`, `GENKSYMS`, `GENDWARFKSYMS`, `EXTENDED_MODVERSIONS`; security knobs `MODULE_SIG*`, `MODULE_COMPRESS*`, `MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS`; lookup optimization `MODULES_TREE_LOOKUP`.
- Integration role: gates which objects build in `kernel/module/Makefile` and which code paths are active in `main.c`, `signing.c`, `decompress.c`, `stats.c`, `dups.c`, `tree_lookup.c`, and tracking/debug files.
- Risks/study notes: many options affect on-disk and runtime module ABI expectations, especially `MODVERSIONS`, compression/signing combinations, and force/ignore behaviors. `GENDWARFKSYMS` has strict tooling/debug-info constraints.
