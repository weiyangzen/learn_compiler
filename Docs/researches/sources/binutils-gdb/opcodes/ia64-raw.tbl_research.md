# Research: sources/binutils-gdb/opcodes/ia64-raw.tbl

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-raw.tbl`
- Purpose: tabular RAW dependency specification for IA-64 resources and instruction classes.
- Important symbols/config:
  - Columns are `Resource Name`, `Writers`, `Readers`, `Semantics of Dependency`.
  - Resource namespace is broad: architectural registers (`AR[...]`, `CR[...]`, `PR%`), machine state (`PSR.*`, `CFM`, `IP`), caches/TLB-related abstractions (`ITC`, `DTC`, `ITR`, `DTR`), and generic `memory`.
  - Instruction references mix real mnemonics and abstract/internal classes prefixed `IC:`.
  - Semantics include `none`, `data`, `instr`, `implied`, `impliedF`, `specific`, and references to architectural manual sections.
- Dependencies:
  - Not C code; intended as source input to table generation tooling for IA-64 dependency metadata.
  - Depends conceptually on the mnemonic/class vocabulary used by generated opcode/dependency tables.
- Integration role:
  - Encodes read-after-write hazards and ordering rules used by higher-level dependency analysis.
  - Bridges ISA-visible instructions and internal canonical classes (`IC:*`).
- Risks:
  - Grammar is informal CSV-like text with embedded punctuation and comments in cells; tooling must parse it consistently.
  - Internal class names are compact and dense; typos would be easy to miss.
  - Some semantics reference architecture manual text rather than being self-contained.
- Study notes:
  - Read by resource first, not by file top-to-bottom.
  - `IC:` entries appear to be normalization layers that let one resource rule cover many concrete opcodes.
