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

## `sources/binutils-gdb/opcodes/v850-dis.c`

Purpose: V850 disassembler implementation. It reads target memory through `disassemble_info`, determines instruction length/variant, extracts operands, validates opcode candidates from `v850_opcodes`, and prints assembly syntax.

Important symbols/configuration:
- `v850_cacheop_codes` / `v850_prefop_codes`: encoded-value lookup tables used when printing cache/prefetch operand mnemonics.
- `print_value()`: formatting policy for immediates, displacements, and PC-relative addresses.
- `get_operand_value()`: core extractor. Handles inline bitfields and extension words for `V850E_IMMEDIATE16`, `V850E_IMMEDIATE16HI`, `V850E_IMMEDIATE23`, and `V850E_IMMEDIATE32`; also performs sign extension when operand flags request it.
- Name helpers: `get_v850_sreg_name`, `get_v850_reg_name`, `get_v850_vreg_name`, `get_v850_cc_name`, `get_v850_float_cc_name`, `get_v850_cacheop_name`, `get_v850_prefop_name`.
- `disassemble()`: opcode matcher/printer. It filters `v850_opcodes` by mask/opcode, processor compatibility, and alias suppression; then revalidates operands using operand flags like `V850_NOT_R0`, `V850_NOT_SA`, `V850_NOT_IMM0`.
- `print_insn_v850()`: public entry point. It reads the first 2 bytes, infers 2/4/6/8-byte instruction forms with processor-specific heuristics, fetches the full encoding, calls `disassemble()`, and falls back to `.short`/`.long` if no opcode matches.

Dependencies/integration role:
- Depends on `opcode/v850.h` for opcode/operand tables and flags, `disassemble.h` for `disassemble_info`, `bfd_getl16`/`bfd_getl32` for little-endian decoding, and callback hooks in `disassemble_info` for memory reads and output.
- `info->mach` selects the active processor subset (`PROCESSOR_V850`, `V850E`, `V850E2`, `V850E2V3`, `V850E3V5`), so this file is the architecture-specific formatting/extraction layer on top of shared opcode metadata.
- The code carefully separates decoding from printing: operand extraction happens twice, once for candidate validation and once for output.

Risks:
- Instruction-length detection is heuristic and processor-version-specific; wrong pattern ordering can misclassify variable-length encodings before opcode matching even runs.
- `get_operand_value()` performs extra memory reads for extension words; partial-read behavior depends on `noerror` and can yield zero values during speculative validation.
- `disassemble()` uses string comparisons on opcode names for some formatting exceptions (`stc.w`, `cache`, `pref`, `pushsp`, `popsp`, `dbpush`), which is fragile if opcode naming changes.
- Register-list decoding aborts on unexpected `operand->shift` or unknown register mapping; malformed table data is fatal.
- Fallback printing emits raw `.short`/`.long` chunks, so ambiguous decode failures become opaque to users.

Study notes:
- Read `print_insn_v850()` first: it explains the variable-length front end and processor gating.
- Then trace `disassemble()` with one opcode row from `v850_opcodes` to see how operand flags drive both validation and syntax.
- The most subtle logic is memory-address formatting: `memop` marks the operand position where `disp[reg]` syntax begins, and several special cases override the generic comma/bracket rules.
