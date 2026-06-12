# Research: sources/gcc/gcc/fortran/options.cc

## Purpose
`options.cc` owns GNU Fortran front-end option state. It initializes `gfc_option`, interprets Fortran-specific command-line switches, reconciles them with GCC global options, derives defaults from the requested language standard and optimization mode, and finalizes source-file handling before parsing begins.

## Important APIs/Data Structures
- `gfc_option_t gfc_option`: central mutable front-end option record consumed across parsing, resolution, diagnostics, and runtime metadata generation.
- `gfc_init_options_struct(struct gcc_options *opts)`: seeds language-specific defaults into GCC’s generic option container.
- `gfc_init_options(unsigned int decoded_options_count, struct cl_decoded_option *decoded_options)`: resets front-end option state, standard flags, DEC compatibility bits, runtime-check masks, FPE defaults, and CPP/diagnostic state.
- `gfc_handle_option(size_t scode, const char *arg, HOST_WIDE_INT value, ...)`: main dispatcher for Fortran-only flags such as `-std=*`, `-fcheck=*`, `-ffpe-*`, `-fdec`, `-J`, `-I`, source-form switches, and initialization flags.
- `gfc_post_options(const char **pfilename)`: performs cross-option validation and late defaulting after all options are decoded; also determines source form, include search roots, and some warning policies.
- `gfc_get_option_string()`: reconstructs a filtered option string for the Fortran `compiler_options()` intrinsic.
- Helper routines:
  - `set_default_std_flags`, `set_dec_flags`, `post_dec_flags`
  - `set_init_local_zero`
  - `form_from_filename`
  - `gfc_handle_module_path_options`
  - `gfc_handle_fpe_option`
  - `gfc_handle_runtime_check_option`

## Control Flow
- Startup enters through `gfc_init_options_struct` and `gfc_init_options`, which establish a clean `gfc_option` baseline and initialize preprocessor/diagnostic subsystems.
- During command-line decoding, GCC calls `gfc_handle_option` for each option code. The function first gives CPP-specific options to `gfc_cpp_handle_option`, then applies Fortran-specific behavior via a large `switch`.
- Option parsing is stateful rather than purely local:
  - standard-selection flags overwrite `allow_std`, warning masks, continuation limits, and identifier-length limits;
  - `-fdec` toggles a bundle of DEC compatibility bits and is finalized later by `post_dec_flags`;
  - initialization flags write directly into `gfc_option`’s scalar defaults;
  - include/module path flags update search paths immediately.
- After all options are seen, `gfc_post_options` validates incompatible combinations, applies optimization-derived defaults, translates convenience flags like `-fbounds-check`, normalizes recursion/stack-array behavior, decides fixed vs. free form, and configures line-truncation diagnostics.
- `gfc_post_options` also resolves preprocessed source filenames, injects the source directory into the include path set, updates `lang_hooks.name` for standard variants, and delegates final CPP post-processing to `gfc_cpp_post_options`.
- Runtime metadata support closes with `gfc_get_option_string`, which serializes saved decoded options while intentionally omitting output-control and filename entries.

## Dependencies
- GCC option/driver infrastructure: `opts.h`, `cl_option`, `global_options`, `global_options_set`, `OPTION_SET_P`, `SET_OPTION_IF_UNSET`, `save_decoded_options`.
- Fortran front-end globals and helpers from `gfortran.h`.
- Diagnostics and fatal reporting via `diagnostic.h`, `global_dc`, `gfc_warning_now`, `gfc_fatal_error`, `sorry`.
- Preprocessor integration via `gfc_cpp_init_options`, `gfc_cpp_handle_option`, `gfc_cpp_post_options`, `gfc_cpp_preprocess_only`.
- Include/module path management via `gfc_add_include_path`, `gfc_add_intrinsic_modules_path`, `gfc_check_include_dirs`, `gfc_read_orig_filename`.
- Runtime/standard constants such as `GFC_STD_*`, `GFC_RTCHECK_*`, `GFC_FPE_*`, `GFC_INIT_*`.

## Integration Points
- `parse.cc` and later semantic phases consume `gfc_option` to choose source form, standard acceptance, truncation behavior, OpenMP/OpenACC implications, and runtime-check settings.
- `libgfortran/runtime/compile_options.c` must stay synchronized with the default-standard and initialization behavior called out in comments.
- GCC’s generic optimization and warning flags are adjusted here so later front-end and middle-end phases observe Fortran-specific defaults.
- The `compiler_options()` intrinsic depends on `gfc_get_option_string()` producing a curated, user-visible option summary.

## Risks
- Several defaults are duplicated outside the front end; the explicit “keep in sync” comments signal drift risk, especially for runtime-visible compile options.
- `gfc_post_options` encodes many inter-option implications and overwrite warnings; adding new flags can silently break precedence rules if they are not folded into this late pass.
- Source-form and preprocessing interactions are subtle: mis-handling `#line` style provenance or include-path injection would skew diagnostics and module/include resolution.
- The option parser relies on string matching for comma-separated suboptions such as `-ffpe-*` and `-fcheck=*`; incomplete validation would surface as front-end fatal errors or miscompiled runtime behavior.

## Test/Build Signals
- Strong build-time signal comes from the use of GCC option enums (`OPT_*`) and front-end globals; signature or enum drift will fail compilation quickly.
- Runtime validation is explicit through `gfc_fatal_error`, `sorry`, and targeted warnings for conflicting options, line-length settings, and unsupported precision modes.
- Comments identify externally observable contracts:
  - standard/default initialization must match `libgfortran`;
  - module/include-path setup affects parser and module loading;
  - `lang_hooks.name` and `compiler_options()` output are user-facing build products.
- No standalone tests live in this file; confidence depends on option-handling coverage in gfortran driver/regression tests and on successful end-to-end compilation with varied `-std`, preprocessing, OpenMP/OpenACC, and runtime-check combinations.
