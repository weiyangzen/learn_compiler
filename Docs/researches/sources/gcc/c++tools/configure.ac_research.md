# Research: sources/gcc/c++tools/configure.ac

## Purpose
`sources/gcc/c++tools/configure.ac` is the authoritative Autoconf source for the `c++tools` directory. It defines how the auxiliary C++ modules tools are configured, which feature probes are relevant to the mapper server, what preprocessor macros should be emitted into `config.h`, and which variables should be substituted into `Makefile.in`.

## Important APIs/Data Structures
- Core Autoconf macros form the public configuration API:
  - `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CANONICAL_SYSTEM`, `AC_PROG_INSTALL`, `AC_PROG_CXX`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, `AC_OUTPUT`
  - GCC-specific helper macros such as `ACX_NONCANONICAL_TARGET` and `GCC_BASE_VER`
- Option-processing macros define user-controlled state:
  - `AC_ARG_ENABLE(c++-tools)`
  - `AC_ARG_ENABLE(maintainer-mode)`
  - `AC_ARG_ENABLE(checking)`
  - `AC_ARG_ENABLE(host-pie)`
  - `AC_ARG_ENABLE(host-bind-now)`
- Cache variables like `ac_cv_o_cloexec`, `ac_cv_af_unix`, `ac_cv_epoll`, and peers are the probe result data structures.
- Output variables `CXX_AUX_TOOLS`, `MAINTAINER`, `PICFLAG`, and `LD_PICFLAG` are substituted into later build files.

## Control Flow
The file begins with package initialization and target-name setup, then discovers install and C++ compiler tools. It records paths to `autoconf` and `autoheader` for optional maintainer rebuilds and switches the language context to C++ so compile probes use the correct compiler.

It then processes configuration policy. Auxiliary C++ tools are enabled by default, maintainer mode is disabled by default, and `--enable-checking` defaults to `yes`, with the local policy collapsing that into the `ENABLE_ASSERT_CHECKING` define rather than mirroring the more complex top-level GCC checking matrix.

The next block handles host hardening flags. `--enable-host-pie` sets `PICFLAG=-fPIE` and `LD_PICFLAG=-pie`, while `--enable-host-bind-now` appends `-Wl,-z,now` to `LD_PICFLAG`.

Feature probing focuses on what the mapper server and resolver need from the host:
- `O_CLOEXEC` support for safer file-descriptor creation
- `sys/mman.h` for mapped file reads
- `AF_UNIX` and `AF_INET6` for local and remote socket communication
- `epoll`, `pselect`, or `select` for request multiplexing
- `accept4` for efficient accepted-socket setup
- `inet_ntop` for printable network-address reporting

The script closes by deriving the GCC base version for filesystem paths, then requesting generation of `config.h` and `Makefile`.

## Dependencies
- Includes `../config/acx.m4`, which provides GCC-specific helper macros.
- Depends on Autoconf and Autoheader to turn this source into generated `configure` and `config.h.in`.
- Depends on a usable C++ compiler for almost every feature probe.
- Drives the downstream `Makefile.in` and source configuration expected by `resolver.cc` and the mapper server build.

## Integration Points
- Generates the `configure` script consumed by users and build bots.
- Generates `config.h`, which exposes the probe results to C++ code through defines like `HOST_HAS_O_CLOEXEC`, `HAVE_SYS_MMAN_H`, `HAVE_AF_UNIX`, and `HAVE_EPOLL`.
- Substitutes build and install variables into `c++tools/Makefile.in`.
- Integrates GCC versioning into installation paths through `GCC_BASE_VER`.

## Risks
- The feature-probe set is intentionally narrow and server-focused. Hosts outside the expected Unix-like environments may compile the script but still expose runtime edge cases.
- The comments acknowledge weak Windows/non-Linux coverage around networking checks, so portability regressions are a real risk area.
- Default-enabling the tools means probe mistakes can surface as unexpected build failures on marginal hosts instead of simply skipping the directory.
- Because this file controls generated outputs, even small macro changes can have wide effects across shell logic, C preprocessor state, and makefile substitutions.

## Test/Build Signals
- Successful regeneration into `configure` and `config.h.in` is the first signal that this input is syntactically valid for Autoconf tooling.
- Successful `./configure` runs that emit `Makefile` and `config.h` confirm that the macro logic, substitutions, and compile probes are coherent on a given host.
- Probe success or failure is externally visible through the defines later consumed by the C++ sources and through the substituted PIE/bind-now linker flags.
- A successful `g++-mapper-server` build is the end-to-end signal that the chosen configuration settings match the implementation requirements.
