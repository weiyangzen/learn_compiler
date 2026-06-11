# Research: sources/bpf-next/arch/riscv/include/asm/alternative-macros.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/include/asm/alternative-macros.h`
Purpose: macro framework for encoding vendor-specific alternative instruction patches in asm or inline asm, with compile-time config gating.

Important symbols/configuration: `ALT_ENTRY`, `ALT_NEW_CONTENT`, `ALTERNATIVE_CFG`, `ALTERNATIVE_CFG_2`, public `ALTERNATIVE()` and `ALTERNATIVE_2()`. Under `CONFIG_RISCV_ALTERNATIVE`, emits `.alternative` metadata and replacement instruction subsections; otherwise degrades to original code only.

Dependencies/integration: consumed by vendor errata and cpufeature patch sites; paired with runtime walkers over `struct alt_entry` in errata code.

Risks: length-balancing `.org` directives are delicate; replacements use `.option norvc` and `.option norelax`, so patched instruction sequences must match expected sizing. Mis-sized old/new snippets can corrupt nearby code.

Study notes: this header is the source-level interface to the alternatives system; understanding it clarifies how the errata patchers locate and replace code.
