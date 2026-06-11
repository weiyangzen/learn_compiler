# Research: sources/binutils-gdb/opcodes/tilepro-opc.c

Source group: `group-000581-b5c0aa5fded0`
Grouped report: `Docs/researches/groups/group-000581-b5c0aa5fded0_research.md`

## `sources/binutils-gdb/opcodes/tilepro-opc.c`

Purpose: central TILEPro opcode metadata and decode logic for both assembly-facing and disassembly-facing consumers. The file is mostly declarative tables: opcode descriptors, per-pipeline finite-state decode tables, operand descriptors, special-register name tables, and helper routines that turn bundle bits into decoded instructions.

Important symbols/configuration:
- `tilepro_opcodes[397]`: master opcode table. Each entry ties mnemonic, enum id, pipe availability, operand indexes per pipe, and, outside `DISASM_ONLY`, fixed-bit masks/values used for encoding/validation.
- `DISASM_ONLY`: major build switch. Kernel/libc builds include `<asm/opcode-tile.h>` and omit assembler-only metadata; normal binutils builds include `"opcode/tilepro.h"` and keep relocation/encoding data.
- `decode_X0_fsm`, `decode_X1_fsm`, `decode_Y0_fsm`, `decode_Y1_fsm`, `decode_Y2_fsm`: compact trie/FSM tables for bundle decoding. `BITFIELD(start,size)` encodes which bits to inspect next; `CHILD(index)` jumps to another node.
- `tilepro_bundle_decoder_fsms`: dispatches pipeline enum to the corresponding FSM root.
- `tilepro_sn_opcodes`, `tilepro_sn_route_encode`, `tilepro_sn_route_decode`, `tilepro_sn_direction_names`, `tilepro_sn_dest_map`: support the separate “SN” short-instruction/routing encoding space.
- `tilepro_operands[43]`: operand schema table. Each operand defines type, relocation, bit width, signedness, PC-relative scaling, and `create_*`/`get_*` accessors supplied elsewhere.
- `tilepro_sprs`, `tilepro_num_sprs`, `get_tilepro_spr_name`: sorted SPR name database plus binary-search lookup.
- `tilepro_register_names`: canonical GPR/network register names.
- `find_opcode()`: walks an FSM until it lands on a terminal opcode enum.
- `parse_insn_tilepro()`: top-level bundle decoder; selects X vs Y encoding, decodes each pipe, sign-extends operands, and converts PC-relative addresses to absolute bundle addresses.

Dependencies/integration role:
- Depends on `bfd.h` reloc enums via `BFD_RELOC(x)`, TILEPro operand/opcode type definitions from `opcode/tilepro.h` or kernel header equivalents, and many `create_*`/`get_*` helpers declared elsewhere.
- Integrates directly with assembler/disassembler backends: this file is effectively the ABI description of TILEPro instruction encodings and special registers.
- `parse_insn_tilepro()` is the visible runtime entry point for disassembly-like consumers; the static tables drive encoding/decoding consistency across the toolchain.

Risks:
- The file is data-heavy and likely generated; manual edits are brittle. A single bad constant can silently misdecode instructions.
- `find_opcode()` relies on sentinel arithmetic (`next <= TILEPRO_OPC_NONE`, `next - TILEPRO_OPC_NONE`) and correct FSM layout; corruption here breaks all decoding.
- `parse_insn_tilepro()` always scales address operands by `TILEPRO_BUNDLE_SIZE_IN_BYTES` and adds `pc`; correctness depends on operand metadata being exact.
- `get_tilepro_spr_name()` assumes `tilepro_sprs` stays numerically sorted for `bsearch`.
- Alias-like entries such as `.sn` forms and duplicated encodings (`moveli.sn`/`movelis`) mean consumers must rely on table order/canonicalization rather than mnemonic uniqueness.

Study notes:
- Start with `parse_insn_tilepro()` and `find_opcode()`; they show how the giant tables are actually used.
- Then map one opcode row to its operand descriptors in `tilepro_operands[]` to understand the table schema.
- The X/Y pipeline split and bundle-encoding mask check are the key architectural concepts in this file.
