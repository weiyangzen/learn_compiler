# Research: sources/coccinelle/engine/lib_engine.ml

## Purpose
This module defines the shared engine-side types that connect CTL predicates, metavariable bindings, and transformation annotations. It is the small type hub used by matching, printing, and transformation code.

## Important APIs/Data Structures
- `predicate` enumerates control-flow and match predicates such as `InLoop`, `After`, `Match`, `Label`, `BindGood`, and `FakeBrace`.
- `ctlcocci` specializes `Wrapper_ctl.wrapped_ctl` to engine predicates and SmPL metavariables.
- `metavar_binding_kind2` extends normal `Ast_c` bindings with parenthesis, label, and plus/minus bookkeeping values.
- `model`, `transformation_info`, and `numbered_transformation_info` define the shapes passed between CTL integration and the transformer.
- `equal_binding` compares binding lists modulo ordering.

## Control Flow
The file is almost entirely declarative. The only executable logic is `equal_binding`, which sorts and compares two binding lists to normalize order before equality checks.

## Dependencies
It depends on `Ograph_extended`, `Ast_cocci`, `Ast_c`, `Wrapper_ctl`, `Ast_ctl`, and `Control_flow_c`. The type choices reveal that the engine spans parsed C ASTs, CTL formulas, and CFG node identities at once.

## Integration Points
`pattern_c.ml`, `transformation_c.ml`, `pretty_print_engine.ml`, `ctltotex.ml`, and `postprocess_transinfo.ml` all consume these definitions. Any change to `predicate` or binding variants propagates broadly across printing, matching, and transformation.

## Risks
This is a high-coupling file: type churn here can break many modules at once. `equal_binding` relies on generic `compare`, which is convenient but can become fragile if future binding payloads contain values with problematic comparison semantics.

## Test/Build Signals
The main signal is compile-time compatibility across the engine. The fact that multiple printers and transformer paths depend on these variants means build failures will surface quickly when the type graph changes.
