# Research: sources/elfutils/src/Makefile.am

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/Makefile.am`
Purpose: automake build recipe for the `src/` command-line tools in elfutils. It defines which binaries/scripts are built, how they link against internal libraries, and a few generated helper artifacts.

Important symbols/configuration:
- `bin_PROGRAMS`: core utilities like `readelf`, `addr2line`, `ar`, `elfcmp`, `elfcompress`, `elfclassify`, plus optional `stacktrace`.
- `AM_CPPFLAGS`: pulls headers from sibling libraries such as `libelf`, `libdw`, `libebl`, `libdwfl`, `libasm`, `debuginfod`.
- `AM_LDFLAGS`: uses `-rpath-link` into local build outputs; adds `$(STACK_USAGE_NO_ERROR)`.
- `BUILD_STATIC` and `LIBDEBUGINFOD` choose static vs shared internal libs and whether `libdebuginfod` is linked.
- `DEMANGLE` gates `demanglelib = -lstdc++`.
- `USE_LOCKS` adds `libthread.a` and `threadlib.h`.
- `readelf_no_Wstack_usage` etc. disable stack-usage warnings for specific programs.
- `make-debug-archive` is generated from `.in` by substituting transformed install names.

Dependencies/integration:
- Central glue layer between CLI tools and internal elfutils libraries: `libelf`, `libdw`, `libebl`, `libeu`, `libasm`, optional `libdebuginfod`.
- `libar.a` is a local support library used by `ar` and `ranlib`.

Risks:
- Static link recipes encode transitive dependencies manually (`-lz`, `-ldl`, `-lpthread`, curl/json/crypto), so mismatches can break certain configurations.
- Generated manifests (`libar.manifest`, `libthread.manifest`) are build-time artifacts; stale or missing cleanup could confuse packaging/debugging.
- Conditional builds (`ENABLE_STACKTRACE`, `BUILD_STATIC`, `DEMANGLE`) mean feature presence depends heavily on configure-time options.

Study notes:
- Good entry point for understanding which source file becomes which tool and which internal libraries each tool depends on.
- The final `installcheck-binPROGRAMS` rule enforces `--help` and `--version` behavior for installed binaries.
