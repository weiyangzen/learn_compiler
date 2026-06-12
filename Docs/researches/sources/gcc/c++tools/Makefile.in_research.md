# Research: sources/gcc/c++tools/Makefile.in

## Purpose
`sources/gcc/c++tools/Makefile.in` is the configured-template makefile for the GCC `c++tools` directory. It builds the auxiliary C++ modules mapper server `g++-mapper-server`, manages optional installation into GCC's `libexec` hierarchy, supports maintainer regeneration of configury files, and mirrors the built server into `../gcc` so GCC-side tests can use it.

## Important APIs/Data Structures
- Autoconf-substituted variables define the build environment: `srcdir`, `bindir`, `libexecdir`, `target_noncanonical`, `gcc_version`, `PICFLAG`, `LD_PICFLAG`, `CXX`, `CXXFLAGS`, `LDFLAGS`, and `exeext`.
- Build products and inputs are grouped in variables:
  - `MAPPER.O := server.o resolver.o`
  - `CODYLIB = ../libcody/libcody.a`
  - `LIBIBERTY`, switched to the PIC variant when `PICFLAG` is set
  - include search state in `CXXINC`
- The recursive `SRC_CXXFLAGS` make function is a small API for per-source and per-directory compile-flag lookup.
- The `MAINTAINER` variable is used as an execution gate for regenerating `configure` and `config.h.in`.

## Control Flow
The file establishes mostly-empty standard targets first (`all`, `check`, `install`, documentation targets), then overrides them when `@CXX_AUX_TOOLS@` expands to `yes`. In that enabled path, `all` depends on `g++-mapper-server$(exeext)` and on a copied instance placed at `../gcc/g++-mapper-server$(exeext)`.

Compilation uses the `%.o: %.cc` pattern rule, which applies common options (`-fno-exceptions`, `-fno-rtti`), optional PIC flags, recursive source-specific flags, include paths, and dependency-file emission via `-MMD -MP -MF`.

Linking the mapper server is straightforward: `server.o`, `resolver.o`, and `../libcody/libcody.a` are linked together, then `libiberty` is added. If PIE is enabled, the makefile switches `LIBIBERTY` to the PIC archive and adds `PICFLAG` and `LD_PICFLAG` during the link.

The install path is gated by the same `CXX_AUX_TOOLS` setting. Installation creates `$(libexecdir)/gcc/$(target_noncanonical)/$(gcc_version)` and places the server there. Separate maintainer-mode rules rebuild `configure` from `configure.ac` and `config.h.in` from the same source using `autoconf` and `autoheader`.

## Dependencies
- Depends on generated `config.status`, `config.h`, and this `Makefile` being produced by the local configure flow.
- Depends on local sources `server.cc` and `resolver.cc`, plus headers pulled from `../libcody`, `../include`, and `../gcc`.
- Links against `../libcody/libcody.a` and `../libiberty/libiberty.a` or `../libiberty/pic/libiberty.a`.
- Uses helper scripts from the parent tree, notably `../install-sh` and `../mkinstalldirs`.

## Integration Points
- Integrates with GCC tests by copying the built mapper server into `../gcc`.
- Integrates with the Autoconf layer through `config.status`, `configure`, `config.h.in`, and maintainer-only regeneration rules.
- Integrates with GCC's installation layout by computing the versioned `libexec` destination from `target_noncanonical` and `BASE-VER`.
- Integrates with `libcody` and `libiberty`, which provide protocol and utility support required by the server binary.

## Risks
- The build is conditional on `@CXX_AUX_TOOLS@`; if configuration disables the tools, the directory appears healthy but produces no mapper binary.
- PIE handling changes both compile and archive linkage behavior. If the PIC `libiberty` variant is unavailable, PIE-enabled builds can fail late at link time.
- The copy into `../gcc` is convenient for tests but creates a second artifact path that can become stale if developers inspect the wrong binary.
- Maintainer regeneration is intentionally gated; changing `configure.ac` without maintainer mode can leave generated files out of sync until explicitly rebuilt.

## Test/Build Signals
- The primary build signal is successful creation of `g++-mapper-server$(exeext)` and its copy at `../gcc/g++-mapper-server$(exeext)`.
- Dependency-generation health is signaled by `.d` files emitted for `server.o` and `resolver.o`.
- Install health is signaled by the presence of the binary under `$(libexecdir)/gcc/<target>/<version>`.
- Regeneration signals are successful `autoconf` and `autoheader` runs through the maintainer-only rules.
