# Research: sources/dtc/Makefile.dtc

## Purpose
Declares the source inventory for the main `dtc` compiler binary in the legacy make build.

## Important APIs/Data Structures
- `DTC_SRCS` enumerates the core handwritten sources, including `checks.c`, `data.c`, `dtc.c`, tree conversion modules, and utilities.
- Conditionally appends `yamltree.c` when `NO_YAML != 1`.
- `DTC_GEN_SRCS` declares generated parser/lexer sources: `dtc-lexer.lex.c` and `dtc-parser.tab.c`.
- `DTC_OBJS` derives the full object list.

## Control Flow
- Variable-only fragment included by the parent makefile.
- The parent target `dtc: $(DTC_OBJS)` uses these lists to compile and link the main compiler.

## Dependencies
- Generated lexer/parser outputs from flex and bison.
- Optional YAML backend source depending on detected `yaml-0.1` support.

## Integration Points
- Included from the top-level `Makefile`.
- Covers several files in the user’s listed subset directly: `checks.c`, `data.c`, `dtc.c`, `dtc-lexer.l`, and `dtc-parser.y`.

## Risks
- Legacy make builds depend on this list being manually synchronized with the actual compiler modules.
- The conditional YAML source means output feature parity changes with environment detection.

## Test/Build Signals
- Used by make-based CI to decide which compiler sources are built.
- Any omission here would manifest as link failures or missing functionality in the legacy build only.
