# Research: sources/bpf-next/arch/x86/coco/tdx/debug.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/tdx/debug.c`
Purpose: debug printing helpers for TDX TD attributes and TD control bits discovered from TD metadata.

Important symbols/configuration: string tables `tdx_attributes[]` and `tdcs_td_ctls[]`, plus `tdx_dump_attributes()` and `tdx_dump_td_ctls()`.

Dependencies: TDX bit definitions from `asm/tdx.h`, `ARRAY_SIZE()`, and printk.

Integration role: used by `tdx.c:tdx_announce()` to log guest configuration at boot in human-readable form.

Risks: unknown bits are preserved and reported as hexadecimal residue, which is good for forward compatibility; otherwise minimal risk.

Study notes: handy reference for which attribute/control bits the current code knows by name.
