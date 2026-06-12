# Research: sources/gcc/gcc/config/vms/vms.cc

## Purpose
`vms.cc` implements OpenVMS-specific backend/runtime glue for GCC. Its main responsibilities are translating standard C runtime symbol names to VMS/DECCRTL entry points by creating transparent aliases for builtins, selecting VMS startup/runtime behavior for `main`, and providing a no-op code-section hook suitable for VMS’s single-code-section model.

## Important APIs/Data Structures
- CRTL translation flag constants:
  - `VMS_CRTL_MALLOC`, `VMS_CRTL_64`, `VMS_CRTL_FLOAT32`, `VMS_CRTL_FLOAT64`
  - `VMS_CRTL_FLOAT64_VAXD`, `VMS_CRTL_FLOAT128`
  - `VMS_CRTL_DPML`, `VMS_CRTL_NODPML`
  - `VMS_CRTL_BSD44`, `VMS_CRTL_32ONLY`
  - `VMS_CRTL_G_MASK`, `VMS_CRTL_G_NONE`, `VMS_CRTL_GA`, `VMS_CRTL_GL`
  - `VMS_CRTL_FLOATV2`
- `struct vms_crtl_name { const char *name; unsigned int flags; }`
- `static const struct vms_crtl_name vms_crtl_names[] = { #include "vms-crtlmap.h" }`
- `aliases_id`: GC-managed vector of aliased identifier trees.
- Helper `vms_add_crtl_xlat`: marks an identifier as a transparent alias and records it.
- Public functions:
  - `vms_patch_builtins`
  - `vms_function_section`
  - `vms_start_function`

## Control Flow
- `vms_patch_builtins` is the central control path:
  - disables implicit builtin treatment for `fwrite` and `fwrite_unlocked` because VMS behavior is nonstandard,
  - computes `long_double` precision,
  - iterates through `vms_crtl_names`,
  - applies flag-driven naming policy to generate one or more translated symbol names,
  - installs aliases with `vms_add_crtl_xlat`.
- Translation logic handles several cases:
  - skip `32ONLY` entries when long-pointer mode is active,
  - generate DPML `MATH$..._T/S/X` aliases when appropriate,
  - generate `decc$` names with optional BSD, global-data, float, 128-bit, `_2`, and `_64` decorations,
  - decide whether the unqualified source name should map to 32-bit or 64-bit entry points based on pointer-size and `malloc64` options.
- `vms_function_section` always returns `NULL`, leaving code in the default text section.
- `vms_start_function` performs per-function emission-time VMS tasks:
  - under VMS debugging mode, optionally publishes `TRANSFER$BREAK$GO` to identify the entry point,
  - when compiling `main`, emits the `__gcc_main_flags` symbol encoding 64-bit-pointer and POSIX-return-code runtime flags.

## Dependencies
- GCC tree and target infrastructure from `target.h`, `tree.h`, `stringpool.h`, `output.h`, and `dwarf2out.h`.
- `vms-protos.h` for shared declarations.
- Generated include `vms-crtlmap.h`, which is produced by the AWK script and provides the runtime translation table plus `VMS_CRTL_MAXLEN`.
- Global target options such as `flag_vms_pointer_size`, `flag_vms_malloc64`, and `flag_vms_return_codes`.

## Integration Points
- The alias-generation logic directly affects how GCC resolves builtin or library function references on VMS.
- `vms.h` uses `TARGET_ASM_FUNCTION_SECTION` and other macros to route section and function-start behavior into this file.
- `vms_start_function` must stay synchronized with `libgcc/config/vms/vms-ucrt0.c`, as noted in the source comment, because both interpret `__gcc_main_flags`.
- The generated map from `make-crtlmap.awk` is a hard dependency for the translation table.

## Risks
- Alias-generation logic is dense and flag-driven; incorrect combinations can silently map standard names to wrong VMS entry points.
- It relies on fixed-size local buffers sized from generated `VMS_CRTL_MAXLEN`; if generation and use get out of sync, name construction safety degrades.
- Runtime semantics around pointer size and `malloc64` are subtle; a wrong default alias can break ABI expectations without compile-time diagnostics.
- `vms_start_function` encodes protocol with crt0 code, so independent edits on either side can break process startup behavior.

## Test/Build Signals
- Build signal: compilation requires a valid generated `vms-crtlmap.h` and matching VMS option symbols.
- Front-end/runtime signal: builtin references should resolve to aliased VMS symbols in emitted assembly or symbol tables.
- ABI signal: tests should cover short versus long pointer modes, `-mmalloc64`, and long-double precision variants.
- Startup signal: assembly tests for `main` should confirm emission of `__gcc_main_flags`; debug-enabled builds should validate `TRANSFER$BREAK$GO` handling.
