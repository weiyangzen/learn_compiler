# Research: sources/gcc/libgcc/Makefile.in

## Purpose
This is the generated-input makefile template for building `libgcc`, including startup objects, unwind support, soft-float headers, and target-specific source linkage. Within the listed subset, it is the top-level build dispatcher that wires files like `sfp-machine.h`, `crti.S`, and `crtn.S` into the actual build.

## Important APIs/Data Structures
The relevant make variables are `LIB2ADDEH`, `LIBGCC_LINKS`, `md_unwind_def_header`, `md_unwind_header`, `sfp_machine_header`, `cpu_type`, and `EXTRA_PARTS`. Important rules create symlinks for `unwind.h`, `md-unwind-def.h`, `md-unwind-support.h`, `sfp-machine.h`, and `gthr-default.h`, and compile `crti$(objext)`/`crtn$(objext)` from `config/$(cpu_type)/crti.S` and `crtn.S`.

## Control Flow
The file first defines standard libgcc build variables and exception-handling sources. For this subset, the most important flow is target indirection: `config.host` selects headers and startup files, `LIBGCC_LINKS` materializes symlinks into the build directory, and `crt_compile` rules compile startup assembly with the C preprocessor. Extra parts are then pulled into `libgcc-extra-parts`.

## Dependencies
It depends on `config.host`-provided substitutions, the toplevel GCC make environment, and the target-specific source files under `config/*`. The listed AArch64 and ARC `crti.S`/`crtn.S` files are only built when `cpu_type` selects those directories.

## Integration Points
This file is the build-time integration layer for nearly every listed `libgcc/config/*` source. For example, `sfp-machine.h` is not included directly from its source path during build; it is linked into the build tree through the `sfp-machine.h:` rule.

## Risks
Because this file uses indirection heavily, build failures can be non-local: a bad `cpu_type` or `sfp_machine_header` selection shows up here even if the target source itself is correct. Case-insensitive filesystems also get special handling for `assembler-with-cpp`, which implies portability sensitivity around startup assembly.

## Test/Build Signals
Concrete signals from this file are successful creation of the header symlinks in `LIBGCC_LINKS`, successful compilation of `crti$(objext)` and `crtn$(objext)`, and inclusion of the expected unwind/soft-float support objects selected by target configuration.
