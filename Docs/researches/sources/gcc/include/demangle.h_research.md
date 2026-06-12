# Research: sources/gcc/include/demangle.h

## Purpose

This header defines the public interface to GNU demanglers. It exposes option flags, style selection, language-specific demangling entry points, constructor/destructor classifiers, and a lower-level tree API for constructing or printing GNU V3 demangling component graphs.

## Important APIs/data structures

- Demangling option bits: `DMGL_PARAMS`, `DMGL_ANSI`, `DMGL_JAVA`, `DMGL_VERBOSE`, `DMGL_TYPES`, `DMGL_RET_POSTFIX`, `DMGL_RET_DROP`, `DMGL_AUTO`, `DMGL_GNU_V3`, `DMGL_GNAT`, `DMGL_DLANG`, `DMGL_RUST`, `DMGL_STYLE_MASK`, `DMGL_NO_RECURSE_LIMIT`.
- Safety constant: `DEMANGLE_RECURSION_LIMIT`.
- Global style state: `enum demangling_styles` and `current_demangling_style`.
- Style metadata table: `libiberty_demanglers[]` with `struct demangler_engine`.
- Primary APIs: `cplus_demangle`, `cplus_demangle_set_style`, `cplus_demangle_name_to_style`.
- Language-specific entry points: `cplus_demangle_v3`, `java_demangle_v3`, `ada_demangle`, `dlang_demangle`, `rust_demangle`, plus callback-based variants.
- Constructor/destructor classifiers: `gnu_v3_ctor_kinds`, `gnu_v3_dtor_kinds`, `is_gnu_v3_mangled_ctor`, `is_gnu_v3_mangled_dtor`.
- Component-tree interface: `struct demangle_component`, `cplus_demangle_fill_*`, `cplus_demangle_v3_components`, `cplus_demangle_print`, `cplus_demangle_print_callback`.

## Control flow

The header describes two different usage levels. The high-level path is string in, string out: callers choose option bits and an optional style, then invoke `cplus_demangle` or a language-specific demangler to convert a mangled symbol into printable text. Style resolution can come explicitly from flags or indirectly from the mutable global `current_demangling_style`.

The low-level path is two-pass GNU V3 demangling. First, `cplus_demangle_v3_components` parses a mangled name into a `demangle_component` tree allocated from a heap block returned through `mem`. Then callers either print that tree into a malloc-allocated string with `cplus_demangle_print` or stream the output incrementally through `cplus_demangle_print_callback`. Helper constructors such as `cplus_demangle_fill_component`, `cplus_demangle_fill_name`, `cplus_demangle_fill_operator`, `cplus_demangle_fill_ctor`, and `cplus_demangle_fill_dtor` allow external code to build compatible trees manually.

## Dependencies

- `libiberty.h`.
- A corresponding implementation for the declared demangler entry points.
- C or C++ callers through the `extern "C"` wrapper.
- Heap allocation for most string-returning and tree-building APIs, except for the callback-oriented low-allocation interfaces.

## Integration points

- Shared by tools that need readable symbol names, such as linkers, debuggers, profilers, or diagnostics pipelines.
- The callback APIs integrate with environments where heap corruption or allocation avoidance matters.
- Global style selection allows a process-wide default, while explicit option bits support per-call control.
- Constructor/destructor classifiers give symbol-analysis code a lightweight path that is cheaper than full pretty-printing.

## Risks

- The header explicitly notes that style selection mutates global state and is not thread-friendly.
- Disabling the recursion limit via `DMGL_NO_RECURSE_LIMIT` can expose callers to stack exhaustion on pathological names.
- Most string-returning functions allocate with `malloc`, so callers must own deallocation and handle failure paths carefully.
- The tree API is powerful but easy to misuse: invalid component combinations can fail late at print time rather than at construction.

## Test/build signals

- Compile-time success requires `libiberty.h` compatibility and matching declarations in the implementation.
- Good behavioral signals include correct demangling across the advertised styles and correct option handling for parameters, qualifiers, and return-type printing.
- Stress tests around deep recursion are important because the header documents a hard default recursion limit of 2048.
- Callback variants are useful verification points for low-allocation or heap-damaged scenarios because they exercise a distinct output path.
