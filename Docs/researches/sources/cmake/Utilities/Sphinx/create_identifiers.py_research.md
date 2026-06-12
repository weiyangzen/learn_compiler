# Research: sources/cmake/Utilities/Sphinx/create_identifiers.py

## Purpose
This helper post-processes Sphinx-generated Qt Help project files to insert stable keyword `id` attributes for major CMake documentation object kinds. It exists because Qt Help output alone does not generate the identifier scheme CMake wants for object lookup and cross-reference behavior.

## Important APIs/Data Structures
- `sys.argv[1] + "/CMake.qhp"` is the sole input contract: callers pass a directory, not the full file name.
- The local `mapping` tuple translates human-readable keyword names like `command`, `module`, and `target property` to compact domain type prefixes like `command`, `module`, and `prop_tgt`.
- `newlines` accumulates the rewritten QHP lines before the file is overwritten in place.

## Control Flow
- The script validates argument count and exits with `-1` on any unsupported invocation shape or empty file content.
- It reads the QHP file as text, then iterates line by line looking for `<keyword name="..."` entries matching the predefined mapping.
- For matching lines that do not already have an `id=` attribute and are not synthetic `#index-` entries, it splits around the expected prefix and `#<domain_type>:` fragment, injects `id="<domain_type>/<domain_object>"`, and writes the full file back.

## Dependencies
- It depends on the generated Qt Help file naming convention `CMake.qhp`.
- Its string-splitting logic assumes Sphinx emits keyword lines containing `#<domain_type>:` fragments in the exact format the script expects.

## Integration Points
- This script is launched from the `SPHINX_QTHELP` post-build commands in `Utilities/Sphinx/CMakeLists.txt`.
- Its injected IDs line up with the object categories managed by the custom CMake Sphinx domain, especially command, property, guide, and module references.

## Risks
- Because the parser is based on string containment and `split()` calls, any upstream change in QHP formatting can break rewriting or produce malformed XML.
- The script rewrites the entire file in place without backup, so a partial failure between read and write could leave the generated help project damaged.

## Test/Build Signals
- A successful Qt Help build followed by searchable keywords with stable IDs is the primary signal.
- The script uses process exit codes only; it has no structured diagnostics beyond failing early with `-1`.
