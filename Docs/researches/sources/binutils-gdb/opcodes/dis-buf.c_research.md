# Research: sources/binutils-gdb/opcodes/dis-buf.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/dis-buf.c`
- Purpose: Generic `disassemble_info` helpers for buffer-backed disassembly.
- Important symbols: `buffer_read_memory` bounds-checks reads against `buffer_vma`, `buffer_length`, `octets_per_byte`, and optional `stop_vma`; `perror_memory` reports out-of-bounds addresses; `generic_print_address`, `generic_symbol_at_address`, and `generic_symbol_is_valid` provide default callbacks.
- Dependencies: Uses `dis-asm.h` types and callback conventions, plus `opintl.h` for translatable diagnostics.
- Integration role: Default low-level implementation used by `init_disassemble_info` in `dis-init.c`. Architecture-specific disassemblers call the installed callbacks through `disassemble_info`.
- Risks: Bounds math mixes address-space offsets and octet counts; correctness depends on `octets_per_byte` and `buffer_length` being initialized coherently. Error reporting assumes all failures from `buffer_read_memory` are `EIO`.
- Study notes: The read helper deliberately uses `EIO` because GDB expects it.
