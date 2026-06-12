# Research: sources/cmake/Templates/MSBuild/FlagTables/v143_CSharp.json

## Purpose
This file is the Visual Studio 2022 (`v143`) C# compiler flag table. It preserves the `v142` C# command-serialization model for the newer toolset.

## Important APIs/Data Structures
The file is a JSON array with 75 rows across 38 distinct property names. Its schema is unchanged from earlier C# tables: `name`, `switch`, `comment`, `value`, and `flags`.

The option set in the listed subset matches `v142` at the property-family level and row-shape level, including:
- `DebugType` with `none`, `full`, `pdbonly`, `portable`, and `embedded`.
- `WarningsAsErrors` with both toggle forms and the selective `warnaserror:` payload row marked `UserValue`, `UserRequired`, and `CommaAppendable`.
- Stable families for outputs, platform, optimization, resources, manifests, references/modules, signing, and language version.

From the available evidence, this file looks like a toolset carry-forward rather than a schema expansion.

## Control Flow
The consumer flow is the same as for `v142_CSharp.json`:
1. Parse the JSON table.
2. Match rows by property name.
3. Select enum or boolean variants.
4. Append payloads for user-valued rows.
5. Apply delimiter rules for semicolon- and comma-appendable lists.

This stability is itself a useful integration signal: a version-aware consumer can likely reuse the same C# serialization path for `v142` and `v143` once the correct table is selected.

## Dependencies
The file is valid standalone JSON. Effective dependencies are the common flag-table interpreter, the `v143` toolset selector, and upstream C# property generation that emits compatible values and payloads.

## Integration Points
The table integrates with generated C# build configuration. The main integration surfaces are:
- Debug info generation and symbol-file selection.
- Warning-policy control, including targeted warnings-as-errors.
- Output shaping through project/output/resource/platform options.

## Risks
- Apparent table stability can encourage consumers to bypass version selection entirely, which may become fragile if later `v143` updates diverge.
- Path- and reference-bearing options still require correct quoting and delimiter handling outside the file.
- Empty `comment` fields keep the file machine-oriented; it is not a robust standalone source of user-facing setting descriptions.

## Test/Build Signals
The file parses as valid JSON and contains 75 rows. Build/test-relevant signals include:
- Continued support for portable and embedded debug information.
- Persisted selective warnings-as-errors support through `warnaserror:`.
- Stable coverage of references, modules, outputs, resources, and optimization controls expected of a complete C# compiler flag table.

No executable tests are present. Available validation is JSON correctness and close structural parity with the immediately preceding C# table.
