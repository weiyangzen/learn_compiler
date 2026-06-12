# Research: sources/gcc/gcc/fortran/cpp.cc

## Purpose
`cpp.cc` integrates libcpp preprocessing with the Fortran front end. It parses and stores preprocessing options, initializes libcpp, registers include paths and callbacks, emits preprocessed output, produces dependency information, defines Fortran-specific built-ins, and forwards libcpp diagnostics through GCC diagnostics.

## Important APIs and Data Structures
- `gfc_cpp_init_options`, `gfc_cpp_handle_option`, and `gfc_cpp_post_options` initialize option state, parse relevant command-line switches, and create/configure the libcpp reader.
- `gfc_cpp_init_0`, `gfc_cpp_init`, `gfc_cpp_preprocess`, and `gfc_cpp_done` run the preprocessing lifecycle.
- `gfc_cpp_enabled`, `gfc_cpp_preprocess_only`, `gfc_cpp_makedep`, `gfc_cpp_temporary_file`, `gfc_cpp_add_dep`, and `gfc_cpp_add_target` expose current preprocessing/dependency state.
- `gfc_cpp_add_include_path` and `gfc_cpp_add_include_path_after` register include paths.
- `gfc_cpp_option_data` stores all Fortran preprocessing switches and dependency settings.
- `gfc_cpp_deferred_opt_t` queues `-A`, `-D`, and `-U` options until the cpp reader exists.
- `gfc_cpp_macro_queue` supports delayed `-dU` macro output.
- The file-static `print` structure tracks output file, previous/source tokens, current source line, and line-marker state.

## Control Flow
Option initialization allocates a deferred-option array sized from decoded options and sets defaults. `gfc_cpp_handle_option` switches on GCC option codes, stores simple flags immediately, queues macro/assertion options, and records dependency/include/output settings. `gfc_cpp_post_options` rejects preprocessing-related options without `-cpp`, creates the libcpp reader, maps Fortran option state into `cpp_options`, configures dependency behavior, initializes diagnostics input handling, installs callbacks, and registers include chains.

`gfc_cpp_init_0` opens the output stream or temporary file, handles `-E -o` by redirecting assembler output, adds dependency targets, and reads the main file. `gfc_cpp_init` defines built-ins unless suppressed, applies deferred `-D`, `-U`, and `-A` options, defines kind-availability macros, and optionally emits the working-directory line marker. `gfc_cpp_preprocess` switches to the source file, scans in traditional or token mode, optionally dumps macros for `-dM`, writes a final newline, and closes output when appropriate. `gfc_cpp_done` writes dependency files and clears cpp state.

Scanning either consumes tokens with paste/spacing avoidance or reads traditional logical lines. Line callbacks keep output synchronized with source lines using blank lines or `# line` markers. Macro/include/pragma callbacks emit requested dump output. The diagnostic callback maps libcpp diagnostic levels and warning reasons to GCC diagnostic kinds/options.

## Dependencies
The file includes GCC option, target, diagnostic, toplevel, libcpp internal, include path, builtin, and dependency headers. It depends on `cpp_reader`, `cpp_options`, `cpp_callbacks`, `mkdeps`, line maps, global diagnostic context, Fortran options and kind tables, target/system-root macros, and include path registration.

## Integration Points
This is the Fortran driver/front-end bridge to libcpp. It supplies preprocessed temporary files for normal compilation, stdout or named output for `-E`, dependency output for `-M`-style options, macro dumping for `-d*`, include path behavior, and Fortran-specific macros such as `__GFORTRAN__`, `_LANGUAGE_FORTRAN`, `_OPENMP`, and `_OPENACC`.

## Risks
- Many preprocessing options are rejected unless `-cpp` is active; changes in driver defaults can alter this behavior.
- Traditional preprocessing is hard-coded, so nontraditional behavior requires careful option sanitization.
- Output line synchronization is stateful; wrong `print.src_line` or `print.printed` handling can produce malformed preprocessed files.
- Deferred macro options depend on the cpp reader being initialized at the right lifecycle point.
- Dependency file output and `-E -o` handling interact with global output names and must avoid clobbering later compiler output.

## Test and Build Signals
Strong signals include tests for `-cpp`, `-nocpp`, `-E`, `-o`, `-P`, `-C`, `-CC`, `-H`, `-dM`, `-dD`, `-dN`, `-dU`, `-M`, `-MM`, `-MD`, `-MMD`, `-MF`, `-MT`, `-MQ`, `-MP`, `-MG`, include path switches, predefined macros, OpenMP/OpenACC macros, and libcpp diagnostic forwarding. Build signals include successful compilation against current libcpp callback and option APIs.
