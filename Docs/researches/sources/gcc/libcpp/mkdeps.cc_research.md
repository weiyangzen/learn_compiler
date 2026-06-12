# Research: sources/gcc/libcpp/mkdeps.cc

## Purpose
`mkdeps.cc` implements libcpp’s dependency accumulator and emitters. It collects ordinary include dependencies, output targets, vpath simplifications, and C++ module metadata, then writes either traditional Makefile dependency fragments or P1689R5-style JSON dependency data. It also serializes a reduced dependency list for precompiled-header state files.

## Important APIs/data structures
- `class mkdeps`: internal dependency state holder. It owns vectors of `targets`, `deps`, `fdeps_targets`, `vpath`, and `modules`, plus `primary_output`, `module_name`, `cmi_name`, and flags like `is_header_unit`, `is_exported`, `quote_lwm`, and `first_phony_dep`.
- `template <typename T> class vec`: file-local growable array abstraction used instead of STL containers.
- `munge(const char *str, const char *trail = nullptr)`: Make-specific quoting helper for whitespace, `#`, `$`, and backslashes.
- `apply_vpath(class mkdeps *d, const char *t)`: strips configured vpath prefixes and leading `./` sequences from paths before storage/output.
- Public state mutators: `deps_init`, `deps_free`, `deps_add_target`, `deps_add_default_target`, `fdeps_add_target`, `deps_add_dep`, `deps_add_vpath`, `deps_add_module_target`, `deps_add_module_dep`.
- Output routines: `deps_write` delegates to `make_write`; `deps_write_p1689r5` emits JSON.
- Persistence helpers: `deps_save` and `deps_restore` write/read the plain dependency string list used by PCH support.

## Control flow
The typical flow is: create a `mkdeps` object with `deps_init`, add targets and discovered dependencies as preprocessing progresses, optionally record module outputs/imports, then call an output routine. `deps_add_target` keeps a low-water mark (`quote_lwm`) so unquoted targets remain ahead of quoted targets even if inserted later. `deps_add_dep` also tracks whether phony targets should start from the first dependency when the first call is the empty string workaround for PR105412.

For Make output, `make_write` chooses whether to include module dependency rules based on `cpp_reader` options. It emits the main `targets: deps` rule, optional `-MP` phony rules, optional module import rules, phony aliases for module logical names and header units, and an order-only dependency from a CMI to the first compilation target. For P1689R5 output, `deps_write_p1689r5` emits a single-rule JSON object containing `primary-output`, `outputs`, `provides`, and `requires`.

For PCH persistence, `deps_save` writes only the dependency list lengths and strings. `deps_restore` reads them back and conditionally re-adds them, skipping the PCH file itself when requested.

## Dependencies
- Internal headers: `config.h`, `system.h`, `mkdeps.h`, `internal.h`.
- Relies on libiberty/GCC helpers and macros exposed through those headers, including `XRESIZEVEC`, `XDELETEVEC`, `xstrdup`, `lbasename`, `filename_cmp`, `filename_ncmp`, `IS_DIR_SEPARATOR`, `cpp_valid_utf8_p`, `_cpp_get_file_dir`, and `CPP_OPTION`.
- Output formats depend on `cpp_reader` option state and C++ module scanning metadata supplied by other libcpp passes.

## Integration points
- Used by the preprocessor front end through the `cpp_reader->deps` field.
- `pch.cc` calls `deps_save` and `deps_restore` to preserve dependency information across precompiled-header boundaries.
- Make output integrates with classic GCC dependency generation flags, while `deps_write_p1689r5` integrates with newer module dependency consumers.
- Header-unit handling reconstructs a logical include basename using `_cpp_get_file_dir(pfile->main_file)`, so correctness depends on include path bookkeeping elsewhere in libcpp.

## Risks
- `munge` explicitly documents that some Make-special characters cannot be quoted correctly in all current Make implementations; edge-case filenames can still be problematic.
- `p1689r5_write_filepath` silently drops invalid UTF-8 paths except for a TODO comment, so malformed paths can produce incomplete JSON without a real diagnostic.
- The Make module output path is option-sensitive and contains several special cases for header units and order-only dependencies, which increases regression risk around modules support.
- `deps_save`/`deps_restore` persist only plain dependency strings, not the fuller target/module state, so PCH reuse cannot reconstruct all dependency-related metadata from this channel alone.

## Test/build signals
- The file emits externally visible artifacts rather than returning structured diagnostics.
- Build/test signal comes from syntactically valid Make fragments or JSON and from correct PCH dependency replay through `deps_save`/`deps_restore`.
- Error reporting is mostly indirect through failed `fwrite`/`fread` returning `-1`, leaving callers such as `pch.cc` to turn that into `cpp_errno`.
