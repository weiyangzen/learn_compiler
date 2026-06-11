# Research: sources/bpf-next/arch/x86/boot/cmdline.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/cmdline.c`
- Purpose: minimal early-boot command-line parser for real-mode setup.
- Important symbols/configuration: `__cmdline_find_option()`, `__cmdline_find_option_bool()`, simple state machines for word scanning, `myisspace()`.
- Dependencies/integration: uses FS-segment access via `set_fs()` and `rdfs8()` from `boot.h`; wrapped by inline accessors in `boot.h` and reused by compressed boot via textual inclusion.
- Integration role: lets setup and compressed boot read boot arguments before the full kernel parser is available.
- Risks: bounded to a 64KB segment window (`cptr < 0x10000`); boolean parser returns `-1` for missing cmdline pointer but `0` for not found, so callers must distinguish semantics carefully.
- Study notes: for key/value options, last occurrence wins because it continues scanning and overwrites buffer/length on later matches.
