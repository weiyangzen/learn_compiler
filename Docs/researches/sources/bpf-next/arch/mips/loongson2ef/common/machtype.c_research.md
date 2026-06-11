# Research: sources/bpf-next/arch/mips/loongson2ef/common/machtype.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/machtype.c`
Purpose: resolves `mips_machtype` and exposes a user-facing machine string table. `prom_init_machtype()` defaults to `LOONGSON_MACHTYPE`, optionally parses `machtype=` from `arcs_cmdline`, and matches substrings against `system_types[]`; `mach_prom_init_machtype()` is a weak board hook. Risk: substring matching and fixed `MACHTYPE_LEN` make parsing simple but potentially ambiguous or truncation-prone.
