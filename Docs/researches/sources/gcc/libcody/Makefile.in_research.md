# Research: sources/gcc/libcody/Makefile.in

## Purpose
This template Makefile drives non-CMake builds of `libcody` after `configure` substitution. It defines compile/link flags, dependency tracking, maintainer regeneration rules, static library assembly, revision stamping, cleanup targets, and installation of `libcody.a` plus `cody.hh`.

## Important APIs/Data Structures
- Substituted variables: `srcdir`, `prefix`, `CXX`, `AR`, `RANLIB`, `CXXFLAGS`, `LDFLAGS`, `LIBS`, `MAINTAINER`.
- Pattern rules:
  - `%.o: %.cc`
  - regeneration for `configure`, `config.h.in`, `config.h`, `Makefile`, `config.status`
- Main object list `LIBCODY.O`.
- Library target `libcody.a`.
- Revision helpers: `revision.stamp`, `revision`.

## Control Flow
1. Configure replaces `@...@` placeholders with toolchain and path settings.
2. Pattern rules compile each `.cc` into `.o` with dependency files and per-source flags.
3. The `all` target depends on `libcody.a`, which archives the object list and runs `ranlib`.
4. Maintainer-mode gates whether Autoconf-generated files may be rebuilt automatically.
5. Install and clean targets manage deployment and workspace cleanup.

## Dependencies
- Depends on Autoconf output such as `config.status`, `config.h.in`, and substituted compiler/linker variables.
- Uses GNU make features like `$(call ...)`, `vpath`, pattern-specific variables, and automatic dependency inclusion.
- Invokes git opportunistically for revision stamping.

## Integration Points
- Alternative to `CMakeLists.txt` for building the same core sources.
- Controls compilation of `buffer.cc`, `client.cc`, and other libcody sources named in `LIBCODY.O`.
- Installs the public API header `cody.hh`.

## Risks
- The Makefile assumes GNU make semantics and Unix shell tooling.
- Revision stamping and regeneration rules are sensitive to source-tree cleanliness and maintainer-mode configuration.
- Object/source lists are manual and can drift from the CMake build description.

## Test/Build Signals
- Strong build signal: successful `make` must build `libcody.a` and its dependency files.
- `-include $(LIBCODY.O:.o=.d)` provides compile dependency tracking; missing `.d` behavior will show up quickly in incremental builds.
- Install, clean, and maintainer targets provide basic operational checks for packaging workflows.
