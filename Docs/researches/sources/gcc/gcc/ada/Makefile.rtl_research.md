# Research: sources/gcc/gcc/ada/Makefile.rtl

## Purpose

`Makefile.rtl` is the main Ada runtime assembly map for GNAT. It defines which runtime objects, source substitutions, target-specific overrides, and special compile rules are used to build `libgnat`, `libgnarl`, and the prepared runtime source directory.

## Important APIs/data structures

- Large object lists:
  - `GNATRTL_TASKING_OBJS`
  - `GNATRTL_NONTASKING_OBJS`
  - `GNATRTL_ALTIVEC_OBJS`
  - `GNATRTL_SOCKETS_OBJS`
  - `GNATRTL_128BIT_OBJS`
  - `LIBGNAT_OBJS`
  - `LIBGNAT_SRCS`
  - `ADA_INCLUDE_SRCS`
  - `ADA_EXCLUDE_SRCS`
- Source replacement pair lists:
  - `LIBGNAT_TARGET_PAIRS`
  - `DUMMY_SOCKETS_TARGET_PAIRS`
  - `ATOMICS_TARGET_PAIRS`
  - architecture- or OS-specific pair sets such as `X86_TARGET_PAIRS`, `TRASYM_DWARF_*_PAIRS`, and `GNATRTL_128BIT_PAIRS`.
- Build-control variables:
  - `ADAC`, `LLVM_BUILD`, `EH_MECHANISM`, `GNATLIBCFLAGS_FOR_GCCSJLJ`, `SO_OPTS`, `GNATLIB_SHARED`, `ADA_TARGET_PROPERTIES`.
- Procedural targets/rules:
  - `setup-rts`
  - `rts-err`
  - special compile rules for `system.o`, `s-traceb.o`, `s-tasdeb.o`, `a-except.o`, `s-excdeb.o`, `s-assert.o`, `a-tags.o`, `s-memory.o`, and `g-debpoo.o`.

## Control flow

The file's control flow is mostly declarative selection plus a few procedural targets:

- initialize tool-selection variables, including an `llvm-gcc` detection path from `$(ADAC) -v`,
- define baseline object inventories for tasking, non-tasking, sockets, SIMD, and 128-bit support,
- conditionally append target-specific replacement pairs through a long series of `ifeq ($(SELECTED_PAIRS),PAIRS_NONE)` blocks keyed on `target_cpu`, `target_vendor`, `target_os`, and related variables,
- assemble final runtime/source lists such as `LIBGNAT_OBJS`, `LIBGNAT_SRCS`, `GNATRTL_OBJS`, and `ADA_EXCLUDE_FILES`,
- execute `setup-rts` to:
  - recreate the runtime directory,
  - link in target-independent sources,
  - remove excluded or to-be-replaced files,
  - link target-dependent replacements,
  - generate `libgnat.lst` and `libgnarl.lst`,
- compile a handful of sensitive Ada units with non-default optimization/debug/reordering flags to preserve traceback, breakpoint, or exception semantics.

## Dependencies

- Consumed as an included makefile fragment by the Ada build.
- Relies on standard make functions and variables plus a broader surrounding build environment providing `GNAT_SRC`, `RTSDIR`, `LN_S`, `RM`, `MKDIR`, `ADAC`, `ALL_ADAFLAGS`, `ADA_INCLUDES`, and architecture/OS variables.
- Depends on the runtime source layout under `libgnat/` and `libgnarl/`.
- Uses shell commands and filesystem operations during `setup-rts`.

## Integration points

- Integrates the C support library (`adadecode.o`, `adaint.o`, `argv.o`, etc.) into `LIBGNAT_OBJS`.
- Selects target-specific Ada source variants by rewriting canonical filenames to implementation-specific files from `libgnat`/`libgnarl`.
- Emits runtime metadata via `ADA_TARGET_PROPERTIES = -gnatet=ada_target_properties`.
- Bridges compiler configuration and runtime packaging: the object lists ultimately determine what ships in the built runtime and what the binder/debugger/exception system can rely on.

## Risks

- The target-selection matrix is large and heavily pattern-based; subtle target triple changes can redirect the runtime to the wrong pair set or leave `SELECTED_PAIRS` at a generic fallback.
- `setup-rts` removes and replaces files aggressively; incorrect pair lists can silently produce an inconsistent runtime directory.
- Several units require bespoke flags because optimizer behavior can break debuggability or low-level runtime assumptions. Removing those rules would risk semantic regressions that ordinary compile success would not catch.
- `ADA_INCLUDE_SRCS` and `ADA_EXCLUDE_SRCS` are maintained by naming patterns and explicit exception lists, so drift in filenames can produce packaging gaps.

## Test/build signals

- `setup-rts` is the strongest build signal: it materializes the target runtime and generates `libgnat.lst`/`libgnarl.lst`.
- Comments document why specific units are built with `-O0`, `-O1`, `$(NO_SIBLING_ADAFLAGS)`, `$(NO_REORDER_ADAFLAGS)`, or forced debug info; these are source-level signals of fragile runtime behavior.
- `rts-err` delegates to `$(RTSERR)`, indicating an external runtime validation hook.
- `LLVM_BUILD`, `EH_MECHANISM`, and `GNATLIB_SHARED` influence variant selection and therefore are key diagnostic points when the build output is wrong.
