# Research: sources/coccinelle/engine/ctltotex.mli

## Purpose
This interface exposes the single public entry point for CTL-to-LaTeX generation. It keeps the renderer intentionally narrow: callers provide parsed rules plus CTL encodings and receive a written `.tex` file.

## Important APIs/Data Structures
- `totex : string -> Ast_cocci.rule list -> (Lib_engine.ctlcocci * 'a) list list -> unit`
- The signature reveals that only the `Lib_engine.ctlcocci` component of each pair matters; the polymorphic payload is ignored by the renderer.

## Control Flow
The interface is output-only and does not expose incremental printing. Callers must prepare the full rule list and the parallel CTL list before invoking `totex`.

## Dependencies
It depends on `Ast_cocci` and `Lib_engine` types, which makes the printer part of the engine-facing surface rather than a generic utility.

## Integration Points
The executable in `sources/coccinelle/engine/main.ml` calls this signature directly after `Parse_cocci.process` and `Asttoctl.asttoctl`. Any alternative frontend that wants the same TeX artifact can reuse this API without importing the implementation internals.

## Risks
The interface does not encode the requirement that the two input lists have matching lengths; that invariant is only enforced at runtime by the implementation. It also exposes no recovery path for output failures.

## Test/Build Signals
The small surface suggests build breakage will be caught quickly if the implementation changes. Engine test Makefile targets that produce `.tex` files are the practical validation path for this API.
