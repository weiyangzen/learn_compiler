# Research: sources/gcc/gcc/gengtype.h

## Purpose
`gengtype.h` is the shared contract for the `gengtype` generator and its companion parser/state code. It defines the in-memory model used while scanning GCC sources for `GTY` annotations, classifying types, tracking originating files and languages, and selecting output files for generated GC/PCH support code.

## Important APIs/Data Structures
`input_file_st` models a unique source input path, caches its chosen output file in `inpoutf`, records front-end applicability in `inpbitmap`, and carries a plugin flag. The header makes `input_file_by_name` the only legitimate allocator so filename identity can be compared by pointer.

`fileloc` is the common source-location payload used for diagnostics and type/field provenance. `type`, `pair`, `options`, and `nested_ptr_data` are the core semantic nodes:

- `type` is the central graph node, discriminated by `enum typekind`, with union arms for pointers, arrays, and aggregate metadata.
- `pair` is reused for typedef bindings, fields, and global variables by pairing a name with a `type`, options, and a `fileloc`.
- `options` carries parsed `GTY` options as a linked list with string, type, or nested-pointer payloads.
- `enum gc_used_enum` tracks reachability state that later drives code emission.

The header also publishes singleton type instances (`string_type`, `scalar_nonchar`, `scalar_char`, `callback_type`), output-file state via `struct outf`, lexer/parser entry points, state serialization entry points, and constructors such as `new_structure`, `create_pointer`, `create_array`, `create_field_at`, and `note_variable`.

Inline helpers capture several invariants:

- `get_input_file_name`, `get_lang_bitmap`, and `set_lang_bitmap` centralize `input_file` access.
- `union_or_struct_p` normalizes aggregate-kind checks, including `TYPE_LANG_STRUCT`.
- `type_fileloc` exposes source location only for aggregate-like types.
- `FOR_ALL_INHERITED_FIELDS` defines the traversal order for class hierarchies.

## Control Flow
The header itself contains no top-level execution flow, but it defines the object graph that all `gengtype` stages mutate:

1. Input files are interned and annotated with language bitmaps.
2. The parser builds typedef, structure, field, option, and variable lists using the declared constructors.
3. Reachability is computed through `gc_used` and options metadata.
4. Code generation uses `outf`, `get_output_file_with_visibility`, and the type graph to emit GC and PCH helpers.
5. Optional state persistence uses the declared read/write hooks to serialize and reload the graph.

## Dependencies
The header assumes GCC support infrastructure from transitive includes: assertions (`gcc_assert`), printf-format attributes, `UCHAR_MAX`, and memory helpers such as `xmalloc`/`free` for obstack hooks. It also depends on external parser/state implementation units for `yylex`, `parse_file`, `read_state`, and `write_state`.

## Integration Points
This header is the integration boundary between:

- `gengtype.cc`, which owns most construction, analysis, and emission logic.
- Lexer/parser sources, which fill `typedefs`, `structures`, and `variables`.
- State persistence code, which reconstructs the same graph across runs.
- Generated output routing, via `outf`, `output_files`, and file/language metadata.

Because many globals are declared here, the rest of the `gengtype` pipeline shares a single mutable world-state rather than passing explicit context objects.

## Risks
The design is pointer-identity-heavy: `input_file` uniqueness and linked-list ownership are invariants that callers must preserve. Misclassifying `lang_bitmap` membership is explicitly biased toward false positives in the comments because false negatives can drop GC roots. `TYPE_LANG_STRUCT` is intentionally tricky: the same `next` and `lang_struct` links are overloaded to represent both the top-level structure list and same-name per-language variants. Any consumer that assumes a simple tree can mis-handle language-specific aggregates.

The public constructor surface also exposes ordering-sensitive mutations. For example, callers can create undefined or user-defined types before full definitions exist, so later stages must tolerate partial state and reconcile it correctly.

## Test/Build Signals
The file is clearly build-facing rather than runtime-facing. Signals visible in the header include:

- It is the ABI-like interface for the `gengtype` host tool and related generator units.
- Comments reference generated outputs such as `gtype-desc.cc`, indicating that header contracts directly shape emitted build artifacts.
- There are no embedded unit tests or assertions beyond structural helpers; confidence comes from successful generator execution, successful state round-trips, and downstream compilation of generated GC/PCH code.
