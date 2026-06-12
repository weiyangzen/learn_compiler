# Research: sources/gcc/gcc/cfgbuild.h

## Purpose
`cfgbuild.h` is the narrow public header for RTL CFG construction and repair helpers. It exposes predicates for classifying RTL instructions with respect to basic-block boundaries and APIs for creating exception edges or splitting blocks after late RTL insertion.

## Important APIs/Data Structures
- `inside_basic_block_p(const rtx_insn *)`: classifies RTL nodes that can remain inside a basic block.
- `control_flow_insn_p(const rtx_insn *)`: identifies RTL instructions that terminate a block because they can transfer control.
- `rtl_make_eh_edge(sbitmap, basic_block, rtx)`: adds exceptional control-flow edges from an instruction to its landing pad or related handlers.
- `find_many_sub_basic_blocks(sbitmap)`: rescans a set of blocks, splits them where labels/control-flow now require it, and rebuilds edges.
- `find_sub_basic_blocks(basic_block)`: single-block variant of the same repair path.

## Control Flow
The header reflects a two-stage CFG-build workflow:
- classify RTL instructions into “can stay inside a block” and “must terminate/split a block”;
- once code motion or expansion has inserted labels, barriers, jumps, or EH-capable insns, rescan affected blocks and rebuild outgoing edges and profile metadata.

`rtl_make_eh_edge` shows that exception flow is not handled only during initial CFG creation; it is an incremental helper reused while repairing CFG after RTL mutation.

## Dependencies
- RTL core types (`rtx`, `rtx_insn`).
- GCC CFG types (`basic_block`) and bitmaps (`sbitmap`).
- EH metadata and CFG edge creation live in the implementation, but the signatures expose their coupling.

## Integration Points
- RTL expansion and later RTL passes use these helpers when they introduce labels, barriers, jumps, tablejumps, noreturn calls, or new EH behavior inside an existing block.
- CFG cleanup and profile maintenance depend on the repaired graph shape these APIs produce.
- Because `cfgcleanup.cc` includes this header, cleanup and build phases share the same notion of “real” block boundaries and control-transfer instructions.

## Risks
- All APIs assume the caller has identified the correct blocks to rescan; missing a modified block leaves CFG and insn stream out of sync.
- `control_flow_insn_p` is policy-heavy: noreturn calls, sibling calls, nonlocal gotos, traps, and internal exceptions all affect splitting decisions, so target or RTL-semantics changes can silently invalidate callers’ expectations.
- The rescan APIs are graph-mutating and profile-affecting, so callers must expect block numbers, edges, and counts to change.

## Test/Build Signals
- The API is small and purpose-built, which suggests it is invoked from well-defined RTL transformation points rather than generic utility code.
- The presence of both bulk and single-block rescan entry points implies incremental repair is a first-class use case and likely covered by RTL CFG regression tests.
