# Research: sources/cmake/Templates/MSBuild/FlagTables/v142_CSharp.json

## Purpose
This file is the Visual Studio 2019 (`v142`) C# compiler flag table. It preserves the overall C# flag-table shape from earlier versions while adding newer debugging and warning-selection capabilities.

## Important APIs/Data Structures
The file is a JSON array with 75 entries across the same 38 distinct property names seen in earlier C# tables. The schema remains `name`/`switch`/`comment`/`value`/`flags`.

The most visible version changes in this subset are:
- `DebugType` gains a `debug:portable` mapping in addition to `none`, `full`, `pdbonly`, and `embedded`.
- `WarningsAsErrors` gains a payload-carrying `warnaserror:` row marked `UserValue`, `UserRequired`, and `CommaAppendable`, enabling selective warning promotion by code list.

Other major option families remain stable: output type, platform, resources, manifests, signing, debug-symbol generation, optimization, and language versioning.

## Control Flow
The expected consumer logic is:
1. Parse the table.
2. Match rows by property name.
3. Select enum/boolean variants.
4. For value-bearing rows, append payloads after the switch.
5. For `WarningsAsErrors`, support both plain mode toggles and the new comma-appendable targeted warning-code form.

This version demonstrates that even when the set of property names is stable, row-level capabilities can still expand and require parser support.

## Dependencies
The file is valid standalone JSON. It depends on the generic flag-table consumer, a `v142` toolset selector, and upstream C# property producers that can request portable debug info or selective warnings-as-errors payloads.

## Integration Points
Key integration points include:
- Debug artifact behavior via `DebugType`, `DebugSymbols`, and `PdbFile`.
- Targeted warning policy via the expanded `WarningsAsErrors` family.
- Language selection and build-output shaping through `LangVersion`, `OutputType`, and `Platform`.

## Risks
- Consumers that were written against `v140`/`v141` may not recognize `debug:portable` or the value-carrying `warnaserror:` row.
- `CommaAppendable` introduces different delimiter behavior from the semicolon-based path/reference lists elsewhere in the file family.
- Because property-name counts are unchanged, shallow compatibility checks may miss these important row-level semantic additions.

## Test/Build Signals
The file parses as valid JSON and contains 75 rows. The clearest build/test signals are:
- Support for portable debug information, which is relevant to modern symbol-generation workflows.
- Selective warnings-as-errors payload support, indicating finer-grained diagnostic policy can be serialized through this table.
- Continued coverage of output, optimization, resource, and signing options expected for a production C# build.

No executable tests are embedded. The available validation evidence is correct JSON parsing and the internally consistent row-level expansions over prior C# tables.
