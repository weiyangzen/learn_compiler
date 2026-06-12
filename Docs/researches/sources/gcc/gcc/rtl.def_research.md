# Research: sources/gcc/gcc/rtl.def

## Purpose
This file is the declarative schema for GCC's Register Transfer Language. Each `DEF_RTL_EXPR` entry defines one RTL code's enum tag, textual name, operand format string, and abstract class. The rest of the RTL implementation, including metadata tables in `rtl.cc`, access macros in `rtl.h`, printers, readers, generators, and tests, is built on top of this definition list.

## Important APIs and data structures
- The core "API" is the repeated macro record:
  - `DEF_RTL_EXPR(ENUM, NAME, FORMAT, CLASS)`
- The four fields define:
  - enum constant in `enum rtx_code`
  - external ASCII name used by readers/printers
  - operand format string interpreted by utilities like `copy_rtx` and `rtx_equal_p`
  - `rtx_class` category such as `RTX_OBJ`, `RTX_INSN`, `RTX_COMPARE`, `RTX_CONST_OBJ`, and others
- Important data-structure families described here include:
  - list and sequencing nodes like `EXPR_LIST`, `INSN_LIST`, `SEQUENCE`
  - instruction-chain nodes like `INSN`, `JUMP_INSN`, `CALL_INSN`, `BARRIER`, `CODE_LABEL`, `NOTE`
  - semantic operators like `SET`, `CLOBBER`, `CALL`, `PARALLEL`, arithmetic ops, compares, conversions, vector ops, and autoincrement addressing forms
  - machine-description-only forms such as `MATCH_*`, `DEFINE_INSN`, `DEFINE_SPLIT`, constraints, automata, attributes, and substitution records

## Control flow
- The file itself has no executable control flow, but it drives control flow elsewhere through data:
  1. `rtl.cc` expands the macro list into length, name, format, class, and size tables.
  2. Readers/printers use the `NAME` and `FORMAT` fields to parse and serialize RTL.
  3. Copying, equality, checking, and accessor macros use `FORMAT` and `CLASS` to decide how to walk or validate operands.
  4. Generator programs consume the machine-description-tail portion to interpret `MATCH_*`, `DEFINE_*`, automaton, and attribute constructs.
- The file is organized conceptually, starting with core compiler RTL objects and ending with machine-description-only records that do not appear in ordinary compiler RTL.

## Dependencies
- Consumed by `rtl.cc` directly and by `rtl.h`-based macro machinery indirectly.
- Its comments explicitly reference companion definitions in `rtl.h` and related generator/printing code.
- The format-string semantics are documented in `rtl.cc`, which means this file and that consumer must stay synchronized.

## Integration points
- `rtl.cc` includes this file multiple times under different `DEF_RTL_EXPR` macro meanings to build executable tables.
- `rtl-tests.cc` depends on the resulting node definitions for constructing and dumping RTL instances such as `BARRIER`, `SET`, `LABEL_REF`, and `PARALLEL`.
- Backend passes, RTL SSA, reload, schedulers, and machine-description generators all share this schema, making `rtl.def` a cross-cutting contract rather than a local definition file.

## Risks
- Small edits here have compiler-wide blast radius. A changed format string or class can silently invalidate copying, traversal, printing, checking, and generator assumptions.
- Documentation comments embedded near each definition are part of the maintenance contract. If a definition's semantics change without matching comment updates, downstream developers can easily make wrong assumptions.
- The file mixes executable-RTL forms with machine-description-only forms. Consumers must know which subset is valid in which phase; the comments note that some infrastructure cannot handle objects like `SEQUENCE` before late passes.

## Test/build signals
- There are no direct tests in this file, but it is exercised transitively by almost every RTL-related build artifact.
- `rtl.cc` compilation is a strong signal because it macro-expands this file into multiple tables that must stay structurally consistent.
- `rtl-tests.cc` offers spot regression coverage for several representative node kinds and format behaviors, but broad confidence mainly comes from whole-compiler and generator builds.
