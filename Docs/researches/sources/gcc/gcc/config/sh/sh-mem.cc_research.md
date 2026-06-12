# Research: sources/gcc/gcc/config/sh/sh-mem.cc

## Purpose
This file implements SH backend expansion helpers for memory and string operations. Rather than lowering everything through generic libcalls, it emits SH-specific RTL sequences for block moves, `strcmp`, `strncmp`, `strlen`, and `memset`, with CPU-, size-, alignment-, and optimization-sensitive strategy selection.

## Important APIs/Data Structures
- `force_into(rtx value, rtx target)` is a local helper that ensures a value ends up in a specific target register.
- `expand_block_move(rtx *operands)` selects between inline piecewise moves and helper-function calls such as `__movmemSI12_i4`, `__movmem_i4_even`, `__movmemSI<bytes>`, and `__movmem`.
- `sh_expand_cmpstr`, `sh_expand_cmpnstr`, and `sh_expand_strlen` emit loop-oriented RTL for string comparison and length scanning.
- `sh_expand_setmem` emits specialized zero/`-1` word loops or generic byte loops for constant-size stores.
- Static `prob_unlikely` and `prob_likely` constants annotate generated branches with profile probability notes.

## Control Flow
- `expand_block_move` exits early for non-constant lengths, favors `movua`-based inline copies on SH4A for unaligned sources, otherwise chooses helper libcalls based on size, alignment, `TARGET_HARD_SH4`, and `optimize_size`.
- `sh_expand_cmpstr` tries an aligned 32-bit loop first, falls back to a byte loop when alignment is unknown or a terminating byte is detected, and byte-swaps word results on little-endian targets before subtracting.
- `sh_expand_cmpnstr` has a fast path for small constant lengths under 32 bytes using word iterations plus tail bytes, and a generic counted byte loop otherwise.
- `sh_expand_strlen` scans words when alignment permits, then backs up and checks the final bytes individually to compute the exact length.
- `sh_expand_setmem` only handles constant lengths; for larger zero/`-1` fills it emits a word loop first, then a byte tail, otherwise it emits a pure byte loop.

## Dependencies
- Includes GCC RTL and expansion infrastructure such as `emit_insn`, `emit_jump_insn`, `copy_addr_to_reg`, `adjust_automodify_address`, and `move_by_pieces`.
- Depends on SH machine patterns like `gen_movua`, `gen_cmpstr_t`, `gen_branch_false`, `gen_dect`, and `gen_jump_compact`.
- Uses `function_symbol` and helper-symbol naming conventions declared elsewhere in the SH backend.

## Integration Points
- Called from SH machine description expanders and string-operation lowering paths.
- Coordinates backend-generated RTL with libgcc or runtime helper symbols for block-move entry points.
- Encodes SH-specific delayed-branch, T-bit, and endianness knowledge that generic expanders do not have.

## Risks
- The file is branchy and architecture-specific, with many special cases for alignment, SH2 versus later cores, delayed-branch mode, and little-endian result handling.
- `sh_expand_setmem` silently returns for non-constant sizes, so callers must have a correct fallback path.
- Helper symbol names and calling conventions are hardcoded; any runtime/library drift breaks generated code.

## Test/Build Signals
- Backend tests should cover constant and non-constant lengths, aligned and unaligned strings, delayed-branch builds, and both endian modes.
- Runtime validation should compare generated `strcmp`/`strncmp`/`strlen`/`memset` semantics against libc across edge cases like zero-length and early-NUL inputs.
- Link tests should verify helper symbols such as `__movmem*` resolve for the SH multilibs that need them.
