# Research: sources/gcc/gcc/rtl-ssa.h

## Purpose
`rtl-ssa.h` is the aggregation header for GCC's on-the-side RTL SSA framework. It does not define new logic itself; instead, it collects the prerequisite GCC infrastructure headers and the RTL SSA component headers needed by clients that want the complete RTL SSA API.

## Important APIs/Data Structures
- The file itself defines only the include guard and the include list.
- It documents required pre-includes in a disabled `#if 0` block:
  - `config.h`, `system.h`, `coretypes.h`, `backend.h`, `rtl.h`, `df.h`
  - plus `INCLUDE_ALGORITHM`, `INCLUDE_FUNCTIONAL`, `INCLUDE_ARRAY`
- It then aggregates:
  - general prerequisites like `pretty-print.h`, `insn-config.h`, `splay-tree-utils.h`, `recog.h`, `regs.h`, `function-abi.h`, `obstack-utils.h`, `mux-utils.h`, `rtlanal.h`, `cfgbuild.h`, `hash-set.h`
  - state providers like `memmodel.h`, `tm_p.h`, `emit-rtl.h`
  - RTL SSA headers including `accesses.h`, `insns.h`, `blocks.h`, `changes.h`, `functions.h`, `predicates.h`, `is-a.inl`, `access-utils.h`, `insn-utils.h`, `movement.h`, `change-utils.h`, `member-fns.inl`

## Control Flow
There is no runtime control flow in this file. The "flow" is compile-time composition: clients include `rtl-ssa.h` to pull in the complete RTL SSA surface, including core node types, utility algorithms, movement/change support, and member-function inline definitions.

The disabled documentation block is important operationally because it encodes the expected inclusion environment and the standard-library feature toggles the RTL SSA headers assume.

## Dependencies
- Depends on many GCC backend headers and the entire RTL SSA subdirectory.
- Exposes transitive dependencies intentionally, making this a convenience umbrella rather than a minimal interface.

## Integration Points
- Intended as the single include for passes or utilities built on RTL SSA.
- Bridges standard GCC backend context with the `rtl-ssa/*` subsystem.
- The header order is part of integration: comments note some includes are needed directly by downstream headers such as `recog.h` or `splay-tree-utils.h`.

## Risks
- Because it is an umbrella header, changes to include ordering or transitive assumptions can break many RTL SSA consumers at once.
- It intentionally increases compile-time coupling; clients that only need one narrow RTL SSA type may pay for a much larger include graph.
- The comments imply that some standard-library feature macros must already be set, so nonstandard include usage can fail in surprising ways.

## Test/Build Signals
- The key build signal is simply that RTL SSA clients can include this header and compile.
- The file's comments explicitly document expected preprocessor setup, which is a strong indicator that inclusion discipline matters.
- There are no runtime tests or logic in this file.
