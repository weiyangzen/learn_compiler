# Research: sources/cmake/Templates/MSBuild/FlagTables/v12_RC.json

## Purpose
This file is a compact flag table for the Visual Studio 2012 resource compiler path, inferred from `v12_RC.json` and the surrounding `MSBuild/FlagTables` directory. It maps MSBuild-style resource compiler properties onto RC command-line switches.

## Important APIs/Data Structures
The file is a JSON array with 8 entries using the same per-row schema as the other flag tables:
- `name`: logical property such as `PreprocessorDefinitions` or `ResourceOutputFileName`.
- `switch`: RC switch fragment such as `D`, `I`, `fo`, or `nologo`.
- `comment`: descriptive label.
- `value`: fixed literal, usually `true` for booleans or empty for user-supplied strings/lists.
- `flags`: markers controlling how user data is attached.

The option surface is intentionally narrow: include paths, preprocessor defines/undefines, output file name, banner suppression, progress display, standard-include suppression, and null-terminated string handling. Three list-like inputs use both `UserValue` and `SemicolonAppendable`, which indicates the consumer can serialize multiple semicolon-separated items into repeated or aggregated RC arguments.

## Control Flow
The file is declarative. The expected consumer flow is:
1. Parse the JSON array.
2. Resolve a property name from resource compiler settings.
3. For boolean rows, emit the fixed switch when the property is enabled.
4. For list/path rows marked `UserValue`, append the supplied value after the switch.
5. Honor append semantics for multi-valued properties marked `SemicolonAppendable`.

Because there are no alternate enum rows for the same property other than simple booleans/user-value rows, the dispatch logic here is simpler than in the CL or Link flag tables.

## Dependencies
The file has no internal imports and is valid standalone JSON. It depends on a shared flag-table interpreter that understands `UserValue` and `SemicolonAppendable`, plus higher-level generator code that selects this RC table for the Visual Studio 2012 toolset.

## Integration Points
The table likely feeds the resource compiler stage of generated Visual Studio/MSBuild projects. The property names align with common resource-compilation settings, while the `switch` values are RC-specific tokens. This makes the file a schema bridge between generated build settings and the RC invocation line.

## Risks
- The file is minimal, so any RC option not represented here must be handled elsewhere or cannot be expressed through this table.
- User-value fields rely on correct quoting/escaping by the consumer; this table only states that values are accepted.
- As a versioned table, it may lag or diverge from newer RC capabilities if reused outside the intended `v12` context.

## Test/Build Signals
The file parses as valid JSON and contains 8 rows. The strongest build signals are:
- `ResourceOutputFileName` confirms this table contributes directly to artifact emission.
- `PreprocessorDefinitions`, `UndefinePreprocessorDefinitions`, and `AdditionalIncludeDirectories` show it participates in dependency resolution and preprocessing.
- `ShowProgress` and `SuppressStartupBanner` indicate the generated build can control RC verbosity.

There are no executable tests in the file itself; practical validation is correct JSON loading and successful RC argument emission by the surrounding MSBuild generation logic.
