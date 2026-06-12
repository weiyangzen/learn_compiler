# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/infer.ml

## Purpose
Implements Menhir’s OCaml-based nonterminal type inference workflow, including mock file generation, `ocamldep` support, invoking `ocamlc -i`, and reading inferred replies back into the grammar.

## Important APIs/Data Structures
- Naming helpers: `ntvar`, `encode`, `decode`.
- Type helpers: `nttype`, `actiondef`, `program`.
- File/invocation helpers: `write`, `depend`, `infer`, `write_query`, `read_reply`.
- Temporary filenames derive from `Settings.base` as `.ml` and `.mli`.

## Control Flow
The module converts grammar semantic actions into a synthetic OCaml program whose exposed tuple of values encodes unknown nonterminal types. `depend` writes temporary mock files, runs `ocamldep`, optionally postprocesses its output, and exits. `infer` writes the mock `.ml`, invokes `ocamlc -c -i`, removes the temporary file on success, and parses the compiler output with `Lexmli`. `read_reply` re-enables output, decodes synthesized variable names back to nonterminal names, and augments `grammar.types` without overwriting explicit `%type` declarations.

## Dependencies
Uses `Stdcompat`, `Syntax`, `Stretch`, `UnparameterizedSyntax`, `IL`, `CodeBits`, `TokenType`, `Interface`, `Action`, `Printer`, `IO`, `Lexmli`, `Lexdep`, `Settings`, `Error`, and `Misc`.

## Integration Points
This module is invoked by `Front` for `--infer`, `--depend`, `--infer-write-query`, and `--infer-read-reply`. It also depends on `Interface.write` because dependency analysis must model both mock `.ml` and `.mli` requirements.

## Risks
The workflow is file-system and toolchain dependent. Name encoding/decoding is string-based and fragile if markers drift. Failures intentionally leave the generated `.ml` behind for debugging. Type inference correctness also depends on up-to-date reply files in the split write/read protocol.

## Test/Build Signals
Major signals are successful `ocamlc -i` / `ocamldep` invocation and correct parsing of their output. The module exits the process for dependency/query modes, so integration tests need to treat those as terminal flows.
