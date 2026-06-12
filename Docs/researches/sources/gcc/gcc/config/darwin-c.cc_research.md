# Research: sources/gcc/gcc/config/darwin-c.cc

## Purpose
Implements Darwin-specific behavior for the C-family front ends. The file covers pragma handling, framework header lookup, Objective-C include registration, Darwin predefined macros, CFString support hooks, and C-family target hook initialization.

## Important APIs/Data Structures
- Pragma handlers: `darwin_pragma_ignore`, `darwin_pragma_options`, `darwin_pragma_unused`, `darwin_pragma_ms_struct`.
- Framework search helpers: `frameworks_in_use`, `add_framework`, `find_framework`, `framework_construct_pathname`, `find_subframework_file`, `find_subframework_header`, `add_system_framework_path`, `add_framework_path`.
- Version helpers: `parse_version`, `version_as_legacy_macro`, `version_as_modern_macro`, `macosx_version_as_macro`.
- Builtin and ObjC hooks: `darwin_cpp_builtins`, `handle_c_option`, `darwin_objc_construct_string`, `darwin_cfstring_ref_p`, `darwin_check_cfstring_format_arg`.
- ObjC top-level asm helpers: `darwin_objc_declare_unresolved_class_reference`, `darwin_objc_declare_class_definition`.
- `darwin_additional_format_types[]` adds `CFString` format recognition.
- Final export: `struct gcc_targetcm targetcm = TARGETCM_INITIALIZER;`.

## Control Flow
- Pragma entry points validate token streams with `pragma_lex`, then mutate GCC front-end state such as `maximum_field_alignment`, `TREE_USED`, or `darwin_ms_struct`.
- Framework registration records system or user framework paths, installs a `missing_header` callback, then retries failed includes via subframework-aware path synthesis.
- Builtin macro emission computes `__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__` from `darwin_macosx_version_min`, sets Apple/Darwin macros, and conditionally exposes ObjC GC and ObjC2 markers.
- `handle_c_option` intercepts `-iframework` and `-fapple-kext` so the front end can register framework paths early.
- ObjC string construction delegates to constant CFString generation when enabled and otherwise falls back while still recording literals in the CFString table.

## Dependencies
- GCC front-end infrastructure: `cpp_reader`, pragma lexing, `lookup_name`, `c_register_pragma`, `add_cpp_dir_path`, `add_path`, `cpp_get_callbacks`.
- Darwin globals and hooks from `darwin.h`/`darwin.cc`: `darwin_ms_struct`, `darwin_constant_cfstrings`, `darwin_build_constant_cfstring`, `darwin_enter_string_into_cfstring_table`, `flag_next_runtime`, `flag_objc_abi`, `darwin_macosx_version_min`.
- libcpp internals via `../../libcpp/internal.h` for include-stack inspection.

## Integration Points
- Connected to the C-family target hook table through `TARGET_HANDLE_C_OPTION`, `TARGET_OBJC_CONSTRUCT_STRING_OBJECT`, `TARGET_STRING_OBJECT_REF_TYPE_P`, and related macro overrides.
- `darwin.h` registers the pragma handlers and include hooks referenced here.
- Objective-C front ends consume the unresolved class-reference emitters for NeXT runtime metadata generation.

## Risks
- Framework search state is global (`frameworks_in_use`, `using_frameworks`), so ordering matters and duplicate framework names intentionally lock to the first hit.
- Version parsing accepts only numeric dotted forms; malformed `-mmacosx-version-min` values degrade to an error path and a conservative macro value.
- The file depends on libcpp internals for subframework lookup, which is powerful but fragile if include-buffer APIs change.

## Test/Build Signals
- No direct tests are embedded; practical signals come from successful Darwin C/ObjC preprocessing and correct handling of `#pragma options`, `#pragma unused`, `-iframework`, and CFString literals.
- Build failures or incorrect predefined macros on Darwin targets would surface integration regressions quickly because this file owns the C-family Darwin hook initializer.
