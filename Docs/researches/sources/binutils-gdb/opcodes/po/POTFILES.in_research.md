# Research: sources/binutils-gdb/opcodes/po/POTFILES.in

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/po/POTFILES.in`
Purpose: gettext source manifest for the `opcodes` subtree. It lists files whose translatable strings should be scanned into message catalogs.

Important symbols/configuration: plain path list only; includes many disassembler/opcode sources, notably the files in this work item such as `or1k-opc.c`, `pdp11-dis.c`, `pj-dis.c`, `ppc-dis.c`.

Dependencies: consumed by GNU gettext tooling rather than by the opcode runtime.

Integration role: governs localization coverage for diagnostics/help text in the opcodes library. If a file with `_()` strings is missing here, those strings will not be extracted.

Risks: manual drift is the main issue; generated or newly added sources with translatable strings can be omitted silently. This file also includes headers in some cases, so consistency matters across build tooling.

Study notes: this is build/i18n metadata, not executable code, but it is relevant for disassembler option/help string translation.
