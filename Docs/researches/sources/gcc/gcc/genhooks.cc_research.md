# Research: sources/gcc/gcc/genhooks.cc

## Purpose
`genhooks.cc` is a small host-side code/documentation generator for GCC target hooks. It consumes hook definitions from `target.def` and related front-end target definition files, then emits either:

- Texinfo documentation with substituted hook signatures and descriptions.
- C preprocessor initializer macros for target-hook defaults.

Its role is to keep hook declarations, default initializers, and documentation synchronized from the same macro source.

## Important APIs/Data Structures
The central data structure is `hook_desc`, whose fields capture a hook's documentation text, return type, fully prefixed name, parameter list, initializer, and documentation category (`docname`). `hook_array` is populated at compile time by redefining `DEFHOOK`, `DEFHOOKPOD`, `DEFHOOK_UNDOC`, and `HOOK_VECTOR_1` before including `target.def` plus several per-language target definition files.

Other key structures:

- `s_hook` records an uppercase hook placement marker and its corresponding index within `hook_array`.
- A hash table of `s_hook` entries maps `@hook NAME` markers in an input Texinfo file to positions in `hook_array`.

The executable surface is minimal:

- `emit_documentation(const char *in_fname)` transforms a documentation source file to stdout.
- `emit_init_macros(const char *docname)` emits `#define` initializers for a hook family to stdout.
- `main` selects one mode or the other based on argument count.

## Control Flow
The program has two independent flows.

For documentation generation:

1. `emit_documentation` opens the input file once to collect every `@hook NAME` placement marker into `start_hooks`.
2. It scans `hook_array` and resolves each documentable hook to a placement entry, failing on missing or duplicate placements.
3. It reopens the input file and streams it to stdout.
4. When encountering `@hook NAME`, it emits one or more hook descriptions starting at the resolved index, stopping when the next documented start-hook is reached.
5. Emission logic distinguishes undocumented hooks (`"*"`), grouped hooks (`doc == 0`), POD hooks without params, and function hooks with `@var{}` wrapping for parameter names.

For initializer generation:

1. `emit_init_macros` filters `hook_array` by `docname`.
2. At nesting level 0 it emits fallback `#ifndef/#define/#endif` wrappers for individual hook defaults.
3. Across nesting levels 0..2 it also reconstructs nested vector-style initializer macros using sentinel entries where `type == NULL`.
4. Unexpected deeper nesting is fatal.

`main` sets `progname` and dispatches to documentation mode when at least three arguments are present, otherwise to initializer mode.

## Dependencies
The file depends on GCC host headers `bconfig.h`, `system.h`, and `errors.h` for platform configuration, allocation/string helpers, hash tables, character utilities, `fatal`, and the global `progname`. Its most important build-time dependencies are the included `.def` files:

- `target.def`
- `c-family/c-target.def`
- `common/common-target.def`
- `d/d-target.def`
- `rust/rust-target.def`
- `jit/jit-target.def`

Those includes are not ordinary headers here; they are macro-expanded data sources that define the entire contents of `hook_array`.

## Integration Points
`genhooks` sits between GCC hook metadata and generated artifacts:

- Texinfo source files provide `@hook` placement markers that anchor emitted documentation blocks.
- Target-definition macro files provide the authoritative hook list, signatures, and default implementations.
- Build rules can redirect stdout to produce files such as target hook definition headers or documentation outputs.

Because hook names are uppercased for placement matching, the documentation source and the macro definitions must stay naming-compatible.

## Risks
The tool is brittle by design in ways that protect consistency. Missing `@hook` placements, duplicate placements, duplicate hook names, or excessive nesting all terminate with `fatal`. That avoids silently incomplete docs/macros, but it also means small format drift in the input Texinfo or `.def` sources can break the generator.

The documentation emitter does a light-weight token parse with `fscanf` and fixed-size buffers, so it assumes conventional formatting. It is not a general Texinfo parser. Grouped-hook behavior also depends on sentinel entries in `hook_array`; if the macro source layout changes, documentation grouping and nested initializer emission can both become invalid.

## Test/Build Signals
This file is purely a build generator. Observable signals in the source include:

- Output is written only to stdout, implying build scripts are expected to redirect it into generated files.
- `fatal` is used for structural validation, so successful execution is itself a build-time consistency check.
- There are no in-file tests; validation comes from whether generated headers and Texinfo are produced without fatal errors and are accepted by downstream compilation/documentation steps.
