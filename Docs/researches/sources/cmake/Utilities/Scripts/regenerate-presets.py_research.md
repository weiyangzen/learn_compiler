# Research: sources/cmake/Utilities/Scripts/regenerate-presets.py

## Purpose
This generator is the authoritative bridge from `Help/manual/presets/schema.yaml` to two derived artifacts: reStructuredText property documentation files and the machine-readable `schema.json` for CMake presets. It centralizes versioned schema evolution, reference handling, and preset diagnostic property synthesis so maintainers do not hand-edit multiple parallel representations.

## Important APIs/Data Structures
- Global state `LATEST`, `TYPES`, and `REFS` tracks schema version bounds, globally declared types, and reference usage spans while the schema tree is being resolved.
- The value-model class hierarchy is the core abstraction: `Value`, `Object`, `Ref`, `Array`, `Union`, `Variant`, `Property`, and `CommentProperty` each know how to expose nested objects, propagate version spans, emit JSON schema fragments, and sometimes emit Sphinx documentation blocks.
- `Diagnostic` stores `presetName`, `cliName`, and `since`, and is used to synthesize `warnings.*` and `errors.*` preset properties from `cmDiagnostics.h`.
- Helper functions `trimSpans`, `combineSpans`, `findSpan`, and `spanRef` are the version-interval engine; `buildValue()` is the polymorphic constructor that turns raw YAML nodes into the class hierarchy.

## Control Flow
- `main()` loads `schema.yaml`, strips the top-level `definitions`, captures the current preset schema version into `LATEST`, and normalizes whitespace in descriptions through `trimDescriptions()`.
- It reads diagnostics from `Source/cmDiagnostics.h` using `readDiagnostics()`, then injects generated warning/error boolean properties into the configure preset schema through `buildDiagnosticsSchema()` and `mergeDiagnostics()`.
- Next it constructs global type objects from the YAML `types` list, computes version spans, resolves inter-type references, clears provisional `REFS`, and parses the top-level schema into an `Object` tree.
- After resolving references against the full object/type map, it recalculates type spans based on actual root-object usage, then asks each object for documentation text and writes `<object>-properties.rst` files where applicable.
- Finally it emits one per-version root schema variant, adds all accumulated definitions, and writes the combined JSON Schema document to `schema.json`.

## Dependencies
- The script depends on `yaml.safe_load` for schema input, `json.dumps` for the final schema output, and a fixed workspace-relative layout rooted at `Path(__file__).parent.parent.parent`.
- Its diagnostic augmentation depends on the macro table format in `Source/cmDiagnostics.h`, specifically the `CM_FOR_EACH_DIAGNOSTIC_TABLE` and `SELECT(...)` entry layout.
- It also depends on the schema YAML following the generator’s expected conventions, including custom `type`, `anyOf`, `variant`, `revisions`, `since`, `until`, and `sort` keys.

## Integration Points
- The generated `.rst` property fragments are consumed by the Sphinx documentation pipeline, especially the custom preset roles/directives in `Utilities/Sphinx/cmake.py`.
- The generated `schema.json` is the machine-facing artifact exposed to editors, tooling, and users validating `CMakePresets.json` files.
- The file deliberately keeps documentation and JSON schema generation coupled so versioned fields and diagnostic properties cannot drift between representations.

## Risks
- The implementation uses mutable global state and in-place dictionary mutation while recursively constructing schema nodes, so debugging span or reference bugs can be subtle.
- The generator is tightly coupled to the structure of both `schema.yaml` and `cmDiagnostics.h`; format changes in either input can produce broken docs, broken schema output, or both.
- Version-span correctness is central to the output. If `trimSpans`, `combineSpans`, or reference-span recomputation is wrong, emitted `$ref` targets and version-specific definitions can become internally inconsistent without obvious syntax errors.

## Test/Build Signals
- The script prints a line for each generated reST property file, which is the first runtime signal that object discovery worked.
- Successful rewriting of `Help/manual/presets/schema.json` without exceptions is the build artifact signal.
- A downstream Sphinx build and schema-validation use case are the best end-to-end checks because they exercise both emitted artifact families.
