# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/Makefile.am

## Purpose
`Makefile.am` is the authoritative Automake source for building, testing, and installing `stdcompat` in its Autotools-based packaging path. It enumerates the module set, declares conditional artifact production, and defines how generated OCaml libraries and stub libraries are built.

## Important APIs/Data Structures
- Core file inventories:
  `EXTRA_DIST`, `MODULES`, `MODULES_native`.
- Installation target:
  `mypkg_SCRIPTS` includes `META`, compiled interfaces, archives, and stub libraries.
- Toolchain/config variables:
  `DLLEXT`, `LIBEXT`, `PACKAGES`, `OCAMLFLAGS`, `OCAMLCFLAGS`, `OCAMLLDFLAGS`, `OCAMLLIBFLAGS`.
- Conditional feature knobs:
  `OCAML_SUPPORTS_BYTECODE`, `OCAML_SUPPORTS_NATIVE`, `OCAML_SUPPORTS_SHARED`, `OCAML_SUPPORTS_BIN_ANNOT`, `OCAML_SUPPORTS_NO_ALIAS_DEPS`, `OCAML_SUPPORTS_ALERT`.
- Key rules:
  `.mli.cmi`, `.ml.cmo`, `.ml.cmx`,
  `stdcompat__stubs.$(OBJEXT)`,
  `libstdcompat__stubs$(LIBEXT)`,
  `stdcompat.cma`, `stdcompat.cmxa`, `stdcompat.cmxs`,
  `depend`, `test`, `install-exec-hook`.

## Control Flow
- Module lists define the package contents and drive compilation ordering through dependency generation.
- Conditional blocks decide whether bytecode, native, shared, bin-annot, and alert-related artifacts are emitted for the current compiler.
- Build flow:
  compile stub C code,
  build stub library via `ocamlmklib`,
  compile OCaml modules to bytecode/native as supported,
  archive them into `stdcompat.cma` and `stdcompat.cmxa`,
  optionally build `stdcompat.cmxs`.
- `depend` copies `stdcompat__native.ml_byte` to `stdcompat__native.ml` temporarily and runs `ocamldep`.
- `test` builds `stdcompat_tests$(EXEEXT)` from `stdcompat.$(CMAX)` plus `stdcompat_tests.ml`, then executes it.
- `install-exec-hook` copies the dynamic stub library into `$(libdir)/stublibs` and records ownership metadata.

## Dependencies
- Automake and the Autoconf-generated substitution variables.
- OCaml tools: `ocamlc`, `ocamlopt`, `ocamldep`, `ocamlmklib`.
- Generated sources and `.in`-derived files not listed in this work item but referenced through the build.

## Integration Points
- Source of truth for generated `Makefile.in`.
- Coordinates Autotools packaging with OCaml build artifacts and stub library installation conventions.
- The `test` target is consumed by the CI `build-make*.sh` scripts.

## Risks
- Large manually curated module inventories are easy to desynchronize from actual source generation.
- Platform-specific library extension logic (`DLLEXT`, `LIBEXT`) and explicit stublib installation are portability-sensitive.
- The build mixes generated and committed files; stale generated files can derail this path.

## Test/Build Signals
- Encodes the Make-based build and test signals used in CI.
- Conditional support variables show the package is designed to span many OCaml compiler capabilities.
