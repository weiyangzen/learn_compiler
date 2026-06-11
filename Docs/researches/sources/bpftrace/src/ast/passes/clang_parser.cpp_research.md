# Research: sources/bpftrace/src/ast/passes/clang_parser.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/clang_parser.cpp`
- Purpose: parses user C definitions and generated BTF-backed headers with libclang, then extracts macros, enums, and struct field layouts into bpftrace’s type registries.
- Important symbols/config: `ClangParserHandler` owns libclang index/TU and diagnostics; `parse()` builds an unsaved main header plus embedded stdlib headers and optional generated BTF header, configures include paths and `-DBPFTRACE_HAVE_BTF`, detects BTF redefinition conflicts, iteratively resolves incomplete record/enum types and unknown typedefs from BTF, then walks the TU to collect macros, enums, and struct fields; `get_sized_type()` maps Clang types into `SizedType`.
- Dependencies: libclang C API, embedded stdlib headers, system include discovery, `BPFtrace` BTF/struct registries, AST program C statements, utility subprocess/path/string helpers.
- Integration role: this is the type-ingestion stage for `struct`/`enum`/`#define` content written in scripts or imports. It populates `CDefinitions` and `bpftrace.structs`, enabling later semantic analysis and codegen.
- Risks: substantial complexity around BTF fallback/conflict handling; parsing depends on system include discovery and installed `clang-$LLVM_VERSION_MAJOR`; unknown typedef and incomplete-type recovery are iterative best-effort loops; forward declarations and overrides in struct storage are subtle.
- Study notes: distinguish two outputs: `definitions` (macros/enums for AST use) and side effects on `bpftrace.structs` (field/type layouts). The BTF conflict rule is strict: once user definitions redefine kernel/BTF types, generated BTF types are disabled.
