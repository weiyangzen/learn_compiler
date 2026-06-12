# Research: sources/gcc/gcc/gcc.h

## Purpose
`gcc.h` is the public driver-facing header for code that links against `gcc.cc`. Its main job is to expose the top-level `driver` orchestration class plus the language-specific hooks and exported entry points needed by front ends and spec-processing code.

## Important APIs/Data Structures
- `class driver` packages the GCC driver's top-level workflow into smaller methods instead of one large `main`.
- `driver::main(int argc, char **argv)` is the primary entry point for command-line processing.
- `driver::finalize()` exposes the deferred cleanup/final-action phase when the instance is created with external lifetime control.
- Private `driver` helpers divide work into argument expansion, option decoding, global initialization, specs setup, input preparation, linker invocation, jobserver detection, and final exit code computation.
- `spec_function` maps a textual spec function name to the C callback that implements it.
- Exported functions from `gcc.cc` are `do_spec`, `record_temp_file`, and `set_input`.
- Required external hooks are `lang_specific_driver`, `lang_specific_pre_link`, `driver_get_configure_time_options`, plus shared globals such as `n_infiles`, `lang_specific_extra_outfiles`, and `outfiles`.

## Control Flow
The structure of `driver` shows the intended driver pipeline. `main` is expected to set the program name, expand `@file` arguments, decode options, run global initialization, build multilib/spec state, set environment variables such as `COLLECT_GCC`, validate options, optionally print-and-exit, prepare input files, execute specs on those inputs, maybe run the linker, perform final actions, and derive the process exit code. The hook layout also shows two explicit extension points: one before general argument processing and one immediately before linking.

## Dependencies
This header depends directly on `version.h` and `diagnostic-core.h`. It also relies on types declared elsewhere in the driver subsystem, notably `cl_decoded_option` and `option_proposer`.

## Integration Points
- `gcc.cc` provides the concrete implementations for the exported driver helpers.
- Language front ends must provide `lang_specific_driver` and `lang_specific_pre_link`.
- Spec-processing code integrates through `spec_function` and `do_spec`.
- Tools that need configured option introspection use `driver_get_configure_time_options`.

## Risks
- The interface mixes object state (`driver`) with several external globals and callbacks, so behavior depends on correct cross-module initialization order.
- The language hooks are mandatory link-time contracts; a front end that omits them will fail to integrate.
- Output file handling is partly externalized through `outfiles` and `lang_specific_extra_outfiles`, which makes ownership and sizing assumptions important.

## Test/Build Signals
- This header is primarily a compile/link contract: successful builds require matching definitions for the declared hooks and globals.
- The staged method split in `driver` suggests natural driver-level tests around argument expansion, specs handling, linker invocation, and final exit-code behavior.
- Inclusion of diagnostic infrastructure indicates that error reporting is expected to be routed through GCC's standard diagnostics machinery rather than ad hoc printing.
