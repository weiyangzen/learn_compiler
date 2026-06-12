# Research: sources/gcc/gcc/dwarf2codeview.h

## Purpose

This header defines the public DWARF-to-CodeView interface used by GCC's debug emitter. It exposes the lifecycle and event hooks that let `dwarf2out` feed source lines, lexical blocks, and final DIE trees into the CodeView backend, and it also publishes the builtin CodeView type and attribute constants needed by the implementation.

## Important APIs and Data Structures

- Exported entry points:
  - `codeview_debug_finish`
  - `codeview_source_line`
  - `codeview_start_source_file`
  - `codeview_switch_text_section`
  - `codeview_end_epilogue`
  - `codeview_debug_early_finish`
  - `codeview_begin_block`
  - `codeview_end_block`
  - `codeview_abstract_function`
- Published type-number constants map GCC/DWARF builtin types to CodeView builtin IDs:
  - Scalars such as `T_VOID`, `T_CHAR`, `T_SHORT`, `T_LONG`, `T_QUAD`, `T_REAL32`, `T_REAL64`, `T_BOOL08`, `T_CHAR16`, `T_CHAR32`, `T_CHAR8`
  - Pointer-derived builtins such as `T_32PVOID` and `T_64PVOID`
- Published CodeView record attribute constants:
  - Pointer encoding flags like `CV_PTR_NEAR32`, `CV_PTR_64`, `CV_PTR_MODE_LVREF`, `CV_PTR_MODE_PMEM`, `CV_PTR_MODE_PMFUNC`, `CV_PTR_MODE_RVREF`
  - Pointer-to-member encodings `CV_PMTYPE_D_Single` and `CV_PMTYPE_F_Single`
  - Modifier flags `MOD_const` and `MOD_volatile`
  - Accessibility and method-property values such as `CV_ACCESS_PRIVATE`, `CV_ACCESS_PROTECTED`, `CV_ACCESS_PUBLIC`, `CV_METHOD_STATIC`, `CV_METHOD_VIRTUAL`, and `CV_PROP_FWDREF`

The header itself does not declare private structs; its role is interface and shared constants rather than owning storage layout.

## Control Flow

The control flow implied by this header is event-driven.

- During code generation, `dwarf2out` can notify the CodeView backend about file changes and line-table events with `codeview_start_source_file`, `codeview_source_line`, `codeview_begin_block`, `codeview_end_block`, `codeview_switch_text_section`, and `codeview_end_epilogue`.
- Before final emission, `codeview_abstract_function` can register abstract inline functions for later `S_INLINEELINES` output.
- Once a translation unit DIE is ready, `codeview_debug_early_finish` gives the backend a chance to inspect top-level DIEs and queue symbol/type state.
- `codeview_debug_finish` then performs the final section emission.

The constants declared here shape that later control flow by telling the implementation which CodeView leaf IDs and builtin type encodings to write.

## Dependencies

- Includes `dwarf2out.h` for `dw_die_ref`.
- Includes `flags.h` for feature/configuration flags that the implementation consults.
- Assumes consumers are inside GCC's DWARF emission pipeline; these prototypes are not general-purpose external APIs.

## Integration Points

- The comment explicitly states this is the "Debug Format Interface" used in `dwarf2out.cc`.
- The function prototypes mirror specific DWARF emission milestones, so the header is the contract between GCC's generic DWARF producer and the CodeView-specific backend.
- The constants here are consumed by `dwarf2codeview.cc` to choose builtin type IDs and to encode LF_POINTER, LF_MODIFIER, field accessibility, and forward references consistently.

## Risks

- The interface is thin and stateful: callers must invoke hooks in the expected order for the implementation to build coherent per-function and per-file state.
- The constants are ABI-sensitive to CodeView format definitions. Incorrect values here would corrupt every emitted record even if the implementation logic were otherwise correct.
- There is no namespace isolation beyond the include guard, so these macros are globally visible inside GCC sources and could conflict with future identifiers if reused carelessly.

## Test and Build Signals

- The include guard `GCC_DWARF2CODEVIEW_H` is the main compile-time signal that this header is intended for broad internal inclusion.
- The comment tying the interface to `dwarf2out.cc` is a strong build-graph signal: if CodeView support is enabled, this header participates in GCC's normal debug-emission build.
- No tests or assertions live in the header itself; validation depends on the implementation honoring these prototypes and constants.
