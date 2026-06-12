# Research: sources/gcc/gcc/analyzer/kf.cc

## Purpose
Implements the analyzer's main library of known-function models for builtins, libc/POSIX APIs, sanitizer hooks, and string/memory utilities, then registers them into `known_function_manager`.

## Important APIs/Data Structures
- Base diagnostic type `undefined_function_behavior` for UB-style API misuse that terminates the path.
- Representative handlers:
  - Allocation/lifetime: `kf_alloca`, `kf_malloc`, `kf_free`, `kf_realloc`.
  - Memory ops: `kf_memcpy_memmove`, `kf_memset`.
  - Atomics/internal builtins: `kf_atomic_exchange`, `kf_atomic_exchange_n`, `kf_atomic_fetch_op`, `kf_atomic_op_fetch`, `kf_expect`.
  - Strings: `kf_strlen`, `kf_strchr`, `kf_strcpy`, `kf_strcat`, `kf_strncpy`, `kf_strstr`, `kf_strtok`, `kf_strdup`, `kf_strndup`, `kf_strcasecmp`.
  - Environment/tempfile/error helpers: `kf_getenv`, `kf_putenv`, `kf_mktemp_family`, `kf_errno_location`, `kf_error`, `kf_fopen`.
- Registration helpers: `register_atomic_builtins`, `register_sanitizer_builtins`, `register_known_functions`.
- Factory `make_kf_strlen` is exported for reuse by `kf-analyzer.cc`.

## Control Flow
- Each `known_function` first enforces arity/type assumptions through `matches_call_types_p`.
- Transfer functions usually run in `impl_call_pre` or `impl_call_post` and mutate the `region_model`, constrain results, emit diagnostics, or bifurcate execution.
- Complex APIs split paths with `custom_edge_info`; `realloc` is the clearest example, branching into failure, in-place success, or moved-buffer success and terminating the default path.
- Registration builds a layered catalog: analyzer-only hooks, internal fns, GCC builtins, standard C/POSIX APIs, libc variants, language-specific support, and `std::` namespace aliases.

## Dependencies
- Core analyzer runtime: `known_function`, `call_details`, `region-model`, `call-info`, `pending_diagnostic`, constraint/region abstractions.
- GCC diagnostics and builtin/internal-fn enumerations.

## Integration Points
- Central producer for `known_function_manager` contents.
- Handlers interact with state machines indirectly by shaping regions/constraints that checker SMs later consume.
- Language-specific extension point delegates to `register_known_functions_lang_cp`.
- Several handlers call out to other analyzer subsystems such as fd/file-function registration and varargs builtins.

## Risks
- This file is large and policy-dense; semantic drift between modeled behavior and real library/runtime behavior is an ongoing risk.
- Many handlers intentionally approximate APIs; path splitting and null-termination checks are powerful but can create false positives or false negatives when assumptions are incomplete.
- Registration order matters for discoverability by name/builtin code and for sharing models between builtin and textual spellings.

## Test/Build Signals
- Built only with `ENABLE_ANALYZER`.
- Multiple comments explicitly mention DejaGnu tests and warning options.
- Contains factory exports and registration tables that are natural focal points for regression coverage across many analyzer warnings.
