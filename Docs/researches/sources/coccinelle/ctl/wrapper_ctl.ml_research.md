# Research: sources/coccinelle/ctl/wrapper_ctl.ml

## Purpose
Bridges the generic CTL engine to Coccinelle's wrapped-predicate world by converting label functions, carrying modification metadata, and cleaning witness results into transformation-oriented bindings.

## Important APIs/Data Structures
Defines `wrapped_ctl`, `wrapped_binding`, `labelfunc`, `wrapped_labelfunc`, `wrapped_preprocfunc`, and the `CTL_ENGINE_BIS` functor. Key functions are `wrap_label`, `wrap_preproc`, `unwrap_wits`, `collect_used_after`, `satbis_noclean`, and `satbis`.

## Control Flow
A caller instantiates `CTL_ENGINE_BIS`, wraps predicate labels and preprocessing, delegates evaluation to `Ctl_engine.CTL_ENGINE`, then post-processes witness trees into cleaner binding-oriented results and used-after summaries.

## Dependencies
Depends on `Ast_ctl`, `Ctl_engine`, `Common`, and flag state used when filtering witness output.

## Integration Points
This is the integration seam between the generic model checker and higher-level semantic-patch matching logic that needs predicate modification metadata.

## Risks
Semantic translation happens in both directions here. Bugs can leave the core engine sound while still producing wrong bindings, dropped witnesses, or incorrect modification annotations.

## Test/Build Signals
Type compatibility with the generic engine is the first signal; wrapped example runs from `test_ctl.ml` are the best functional signal.
