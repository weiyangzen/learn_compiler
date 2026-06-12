# Research: sources/gcc/gcc/read-md.h

## Purpose
`read-md.h` declares the data model and interfaces for GCC’s machine-description reader. It defines file-location metadata, constant and enum representations, overload bookkeeping for pattern names, the `md_reader` base class, a no-op reader subclass, and the higher-level `rtx_reader` interface used by full RTL parsing.

## Important APIs/Data Structures
- `class file_location`: filename, line, and column triple used for diagnostics and source mapping.
- `struct md_name`: token buffer plus the expanded string value after constant substitution.
- Constant/enum model:
  - `md_constant`
  - `enum_value`
  - `enum_type`
- Overload model for `@`-prefixed patterns:
  - `overloaded_instance`
  - `overloaded_name`
- `class md_reader`:
  - public file-reading entry points: `read_md_files`, `read_file`, `read_file_fragment`
  - virtual extension point: `handle_unknown_directive`
  - scanner/string methods: `read_char`, `unread_char`, `read_name`, `read_string`, etc.
  - location and condition APIs: `set_md_ptr_loc`, `fprint_md_ptr_loc`, `join_c_conditions`, etc.
  - enum/constant APIs: `lookup_enum_type`, `traverse_enum_types`, `handle_constants`, `handle_enum`
  - iterator/RTL-related hooks declared for implementation in `read-rtl.cc`
  - getters for filenames, positions, string obstack, constants table, overload list
- Private `md_reader` state records:
  - current file name/handle and line/column counters
  - include path linked list
  - obstacks for strings, pointer locations, and joined conditions
  - hash tables for pointer locations, conditions, constants, enums, and overloads
  - fragment filtering bounds and top-level/base-dir metadata
- `class noop_reader`: skips unknown directives.
- `class rtx_reader`: extends `md_reader` with hierarchical RTL reading APIs and compiler-only `reuse_rtx` support.
- Global helpers:
  - `md_reader_ptr`, `rtx_reader_ptr`, `include_callback`
  - inline free functions `read_char()` and `unread_char()` that forward to the singleton
  - diagnostics and utility declarations like `fatal_with_file_and_line`, `n_comma_elts`, `scan_comma_elt`, `lookup_enum_type`

## Control Flow
- The header organizes the reader as an extendable base class:
  - common directive scanning and tokenization live in `md_reader`
  - subclasses define how unknown directives or nested RTL constructs are handled
- The free helper functions assume one active global reader and forward into that object.
- `rtx_reader` adds virtual hooks like `read_rtx_operand`, `handle_any_trailing_information`, and `postprocess`, enabling specialized parsers to customize the handling of RTL forms after the low-level scanner has identified them.
- Private methods such as `handle_file`, `handle_toplevel_file`, `handle_include`, and `add_include_path` show that file orchestration is intentionally internal to the base class.

## Dependencies
- Includes `obstack.h` directly.
- Depends on many GCC core types being available before use: `FILE`, `htab_t`, `rtx`, `vec`, `mapping`, `iterator_group`, `ATTRIBUTE_PRINTF_*`, etc.
- Tied to implementation files `read-md.cc` and `read-rtl.cc`.

## Integration Points
- Backend generator tools and RTL readers include this header to share the same scanner and directive infrastructure.
- The singleton globals make it easy for helper code outside the class to access the current reader without threading references through every parser helper.
- Overload-related structures support machine description pattern naming and resolution beyond simple textual parsing.
- String obstack and pointer-location getters expose storage/services needed by downstream code generators.

## Risks
- The interface is broad and stateful; consumers can become tightly coupled to internal reader representation.
- Singleton access via `md_reader_ptr` and `rtx_reader_ptr` simplifies call sites but makes reentrancy and parallel parsing difficult.
- The header mixes low-level scanning, top-level directive handling, and higher-level RTL reader concerns, so changes can ripple across multiple consumers.
- Many declarations rely on transitive type availability rather than self-contained includes, making include-order mistakes a practical build risk.

## Test/Build Signals
- This header is exercised indirectly wherever GCC generator tools or RTL reader code compile.
- Because it defines core parser object layouts and virtual interfaces, ABI/signature mismatches should surface quickly during compilation.
- Functional validation depends on downstream parsing and backend tests rather than dedicated unit tests in the header itself.
