# Research: sources/gcc/gcc/read-rtl-function.cc

## Purpose

This file implements a specialized RTL dump loader for whole function bodies. It rebuilds `cfun`, the RTL insn chain, basic blocks, CFG edges, register singletons, and selected tree metadata from `print_rtx_function`-style dumps so that GCC can re-ingest textual RTL for testing and `__RTL` compilation flows.

## Important APIs/Data Structures

- `class function_reader : public rtx_reader`
  - owns the parse state for one function dump
  - overrides `handle_unknown_directive`, `read_rtx_operand`, `handle_any_trailing_information`, `postprocess`, and `finalize_string`
  - main helpers include `parse_function`, `create_function`, `parse_insn_chain`, `parse_block`, `parse_edge`, `parse_insn`, `parse_crtl`, `create_edges`, `handle_insn_uids`, and `apply_fixups`
- `class deferred_edge`
  - records `(src_bb_idx, dest_bb_idx, flags)` plus source location until all blocks exist
- `class fixup` and subclasses
  - `fixup_insn_uid` resolves textual insn UIDs back to `rtx_insn *`
  - `fixup_note_insn_basic_block` repairs `NOTE_INSN_BASIC_BLOCK`
  - `fixup_expr` reconstructs `REG_EXPR` / `MEM_EXPR` trees from dump text
- Stateful members that matter:
  - `m_insns_by_uid` for post-parse UID lookup
  - `m_fixups` for delayed repairs
  - `m_first_insn`, `m_bb_to_insert_after`, `m_deferred_edges`, `m_highest_bb_idx`
  - `m_fake_scope` for synthetic decls used by parsed memory expressions
- Exported entry points:
  - `read_rtl_function_body`
  - `read_rtl_function_body_from_file_range`

## Control Flow

1. `read_rtl_function_body*` initializes RTL/emission state, constructs `function_reader`, and reads either a file or line range.
2. `handle_unknown_directive` insists on a top-level `function` directive and rejects `-flto`.
3. `parse_function` reads the function name, calls `create_function`, then dispatches nested `param`, `insn-chain`, and optional `crtl` directives.
4. `create_function` creates or reuses `cfun`, marks it as RTL, creates a dummy decl/block, finalizes it into cgraph, and initializes an empty RTL CFG with entry/exit blocks.
5. `parse_insn_chain` walks top-level blocks and loose insns, while `parse_block` allocates blocks, parses contained insns, and records edge directives.
6. Operand parsing overrides handle dump-specific syntax:
  - `u` operands become deferred insn UID fixups
  - `i`/`n`/`L` operands handle note kinds, insn codes, unspec enums, and optional locations
  - `r` operands parse dump register names, restore `ORIGINAL_REGNO`, and may queue `REG_EXPR` fixups
  - operand code `0` handles `SYMBOL_REF` flags and note basic-block annotations
7. After syntactic parsing, `create_edges`, `handle_insn_uids`, and `apply_fixups` rebuild CFG connectivity and pointer/tree references.
8. Final post-processing rebuilds jump labels and stack-alignment state.

## Dependencies

- Inherits generic RTL parsing machinery from `read-rtl.cc` / `rtx_reader`.
- Uses GCC function and CFG infrastructure from `function.h`, `cfg.h`, `basic-block.h`, `cfgrtl.h`, `emit-rtl.h`, and `tree-cfg.h`.
- Depends on register/global singleton state from `regs.h` and emission state in `crtl`.
- Uses tree/node helpers from `tree.h`, `stringpool.h`, and `varasm.h` to rebuild fake decls and `MEM_EXPR` / `REG_EXPR` associations.
- Integrates with callgraph and ABI state through `cgraph.h` and `function-abi.h`.

## Integration Points

- Consumes the textual format produced by GCC RTL dump writers, especially function-oriented dumps with `function`, `param`, `insn-chain`, `block`, `edge-*`, and `crtl` directives.
- Extends the generic `rtx_reader` so the same low-level RTL parser can be reused for function dumps with extra GCC runtime reconstruction.
- Supports `__RTL`-annotated functions in `cc1` and standalone/selftest loading of `.rtl` fragments.
- Reconstructs enough CFG and insn metadata for later RTL passes, jump-label rebuilding, and verification helpers to run on the imported function.

## Risks

- CFG edge handling is intentionally asymmetric: the parser currently records only `edge-from` edges and `edge-to` edges targeting `EXIT_BLOCK`, with a FIXME noting missing consistency checks.
- `parse_mem_expr` fabricates `VAR_DECL int` placeholders for unknown names, which is pragmatic for testing but can misrepresent real source-level semantics.
- `add_fixup_source_location` is a stub, so parsed location decorations are recognized but not restored into full source-location state.
- Singleton consolidation is critical because many RTL invariants rely on pointer identity; missing a singleton case could create subtle pass failures.
- The parser assumes dump syntax stays aligned with `print_rtx` conventions. Divergence in emitted extras such as `MEM` annotations or `SYMBOL_REF` decorations would break reconstruction.

## Test/Build Signals

- The file contains extensive `#if CHECKING_P` selftests covering edge-flag parsing, register-name decoding, label handling, jump labels, CFG reconstruction, sparse block indices, MEM annotations, repeated vectors, symbol refs, and singleton consolidation.
- Entry points call `initialize_rtl`, `init_emit`, and `init_varasm_status`, indicating this code expects a correctly initialized GCC backend environment before parsing.
- Numerous `gcc_assert`, `fatal_at`, and `error_at` checks provide strong build/debug signals when dump syntax or reconstruction invariants drift.
