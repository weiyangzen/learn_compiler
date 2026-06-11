# Research: sources/binutils-gdb/gdb/xstormy16-tdep.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xstormy16-tdep.c`
- Purpose: full target-dependent implementation for the Sanyo Xstormy16 architecture, including ABI, register model, function calls/returns, prologue analysis, frame unwinding, trampolines, and pointer semantics.
- Important symbols: register numbering `E_*`; ABI helpers `xstormy16_return_value`, `xstormy16_push_dummy_call`, and scalar/struct-return rules; `xstormy16_analyze_prologue` decodes a small instruction subset to infer frame layout; frame cache/unwinder code computes saved registers and CFA for an upward-growing stack; `xstormy16_pointer_to_address`/`address_to_pointer` implement 16-bit function-pointer indirection via `.plt`; `xstormy16_breakpoint` defines the software breakpoint encoding.
- Dependencies/integration: ties into generic GDB arch hooks (`gdbarch_*` setters), DWARF2 unwinding, symbol lookup, memory reads, and objfile section inspection.
- Risks: prologue/epilogue recognition is heuristic and opcode-specific, so compiler variation can break unwinding or `skip_prologue`; function-pointer translation assumes the `.plt` jump-table format shown here; stack-growth direction is unusual and central to correctness.
- Study notes: rich example of a complete architecture port. The most distinctive pieces are upward-growing stack handling and split code-vs-function-pointer address spaces.
