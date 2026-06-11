# Research: sources/binutils-gdb/opcodes/m32r-opinst.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-opinst.c`
Purpose: generated semantic operand-instance table for M32R instructions. It describes what each instruction reads and writes at a semantic level.

Important symbols/configuration: many `sfmt_*_ops` arrays of `CGEN_OPINST`, the master `m32r_cgen_opinst_table`, and `m32r_cgen_init_opinst_table`. Entries classify operands as `INPUT`, `OUTPUT`, conditional references, implicit registers, memory accesses, and machine modes.

Dependencies: CGEN semantic mode/hardware enums plus M32R operand/type enums from the descriptor headers.

Integration role: this metadata is separate from encoding. It is useful for simulators, semantic analysis, or tools that want operand dependency information without re-decoding instruction semantics manually.

Risks: semantic tables can drift from encoding/printing tables without causing immediate assembler failures. There are many implicit pseudo-operands such as `h_gr_SI_14`, `h_memory_*`, `h_lock_BI`, and `condbit`; consumers must understand CGEN’s naming conventions to use them correctly.

Study notes: this file is especially useful for side-effect analysis. It makes link-register writes on branches, accumulator bank usage, lock/unlock behavior, and condition-bit producer/consumer relationships explicit.
