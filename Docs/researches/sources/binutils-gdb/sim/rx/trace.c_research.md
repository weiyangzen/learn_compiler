# Research: sources/binutils-gdb/sim/rx/trace.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/rx/trace.c`
Purpose: RX disassembly/source-tracing support, including symbol filtering, source line lookup, and formatted per-instruction display.

Important symbols/configuration:
- Disassembler memory hook: `sim_dis_read`.
- Symbol preprocessing: `remove_useless_symbols`, `compare_symbols`.
- Output buffering: static `opbuf`, `op_printf`, `op_styled_printf`.
- BFD/disassembly state: `current_bfd`, `symtab`, `code_section`, `code_base`, `info`.
- Source cache: linked-list `Files`, `load_file_and_line`.
- Public entry points: `sim_disasm_init`, `sim_get_current_source_location`, `sim_disasm_one`.

Dependencies:
- BFD + disassembler APIs: `bfd.h`, `dis-asm.h`.
- RX memory/register access via `mem.h`, `cpu.h`.
- `load.h` note ties into endianness handling.

Integration role:
- Supplies source/line data to tracing and to stack-collision diagnostics in `reg.c`.
- `sim_disasm_one` prints mixed source/function/disassembly trace during stepping.

Risks:
- Uses `vsprintf` into a fixed-size static buffer; overflow potential if disassembler output grows unexpectedly.
- Static global state means no multi-instance isolation.
- `load_file_and_line` does path fallback by stripping leading components; helpful but potentially ambiguous.

Study notes:
- The endianness XOR-by-3 logic matches RX simulator memory layout assumptions elsewhere.
- `sim_get_current_source_location` lazily initializes BFD/disassembler state on first use.
