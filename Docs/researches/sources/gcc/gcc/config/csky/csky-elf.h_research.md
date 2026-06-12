# Research: sources/gcc/gcc/config/csky/csky-elf.h

## Purpose
This header defines the bare-metal ELF runtime/toolchain configuration for C-SKY GCC targets. It does not implement algorithms; instead it provides the driver, assembler, linker, startup, and library spec strings that shape how GCC builds and links programs for non-Linux C-SKY environments.

## Important APIs/data structures
- Startup/termination specs:
  `STARTFILE_SPEC` and `ENDFILE_SPEC`, selecting `crt0.o`, `crti.o`, `crtbegin.o`, `crtend.o`, and `crtn.o`.
- Compiler driver specs:
  `CC1_SPEC` translates frontend flags into cc1 behavior, including endianness, PIC preprocessor define, and `ck803s` normalization to `ck803`.
- Assembler invocation spec:
  `ASM_SPEC` forwards architecture, CPU, floating-point, endianness, DSP, trust/security, cache, and extension flags to the assembler.
- Linker/library specs:
  `LINK_SPEC` sets endianness and `-X`;
  `LIB_SPEC` assembles the bare-metal library group with `-lc`, simulator-vs-nosys selection, optional `-lpthread`, and optional `-lcc-rt`.
- Preprocessor toggle:
  `CPLUSPLUS_CPP_SPEC` adds `_GNU_SOURCE` for C++ preprocessing.
- Environment selector:
  `TARGET_CSKY_LINUX` is forced to `0` to disable Linux-only features.

## Control flow
- GCC driver flow is entirely spec-string-driven here:
  `CC1_SPEC` reacts to `-EB`, `-EL`, `-fpic/-fPIC`, and `-march=ck803s`;
  `ASM_SPEC` forwards a larger set of machine options to the assembler;
  `LINK_SPEC` maps endianness options into linker arguments;
  `LIB_SPEC` chooses runtime libraries based on flags such as `-pthread`, `-msim`, and `-mccrt`.
- The header establishes the bare-metal startup sequence by selecting fixed CRT objects in `STARTFILE_SPEC`/`ENDFILE_SPEC`.
- There is no executable control flow in the C sense, but this file controls the build pipeline phase ordering and argument propagation between GCC frontends, assembler, and linker.

## Dependencies
- Depends on GCC's driver/spec-string machinery to interpret `*_SPEC` macros.
- Assumes the named CRT objects and libraries (`crt0.o`, `crti.o`, `crtbegin.o`, `crtend.o`, `crtn.o`, `-lc`, `-lsemi`, `-lnosys`, `-lcc-rt`) exist in the configured bare-metal toolchain/sysroot.
- Serves as a target-environment companion to the main C-SKY backend implementation and declaration headers, especially `csky-protos.h` and the target source files not included in this work item.

## Integration points
- Integrates with GCC driver phases by customizing cc1, assembler, and linker command lines.
- Integrates with bare-metal runtime packaging through fixed CRT file ordering and the simulator-vs-nosys library switch.
- Integrates with the assembler by passing through architecture/extension flags that must match instruction selection in the backend.
- Integrates with conditional backend code through `TARGET_CSKY_LINUX 0`, allowing shared backend code to distinguish bare-metal from Linux toolchains.

## Risks
- Spec strings are easy to drift out of sync with actual assembler/linker option names; that would fail only at build or link time.
- `-march=ck803s` is rewritten to `ck803` only in `CC1_SPEC`; if adjacent toolchain pieces expect a different normalization strategy, users may see inconsistent behavior across phases.
- `LIB_SPEC` hardcodes simulator and `nosys` library choices. Missing or differently named support libraries in the installed toolchain will break links.
- The file forwards many optional architecture flags directly to the assembler. If the assembler accepts a different feature matrix than GCC exposes, users can hit mismatched configuration errors.

## Test/build signals
- Successful bare-metal compile/link tests should show the expected CRT object order and `-lnosys` or `-lsemi` selection, which are the main observable effects of this file.
- Command-line smoke tests with `-EB/-EL`, `-march`, `-mcpu`, floating-point, and DSP/security flags are useful because this header is primarily about argument propagation.
- Build failures related to missing `crt0.o`, `crti.o`, or support libraries are direct environment signals tied to this file’s hardcoded specs.
