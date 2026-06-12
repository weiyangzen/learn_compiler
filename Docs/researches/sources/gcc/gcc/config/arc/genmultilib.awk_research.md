# Research: sources/gcc/gcc/config/arc/genmultilib.awk

## Purpose
`genmultilib.awk` converts ARC CPU definitions from `arc-cpu.def` into GCC multilib makefile fragments. Its output describes the `mcpu=` choices and alias/reuse mappings that GCC's multilib machinery uses for ARC toolchains.

## Important APIs/data structures
- The script is an AWK filter driven by `FORMAT`, reading from standard input and writing to standard output.
- State is stored in arrays such as `cores[]` and `reuse[]`, plus counters `n_cores` and `n_reuse`.
- It parses `ARC_CPU(...)` records and translates ARC feature flags like `FL_MPYOPT_*`, `FL_CD`, `FL_BS`, `FL_DIVREM`, `FL_NORM`, `FL_FPU_*`, `FL_MUL64`, `FL_MUL32x16`, `FL_RF16`, and others into multilib option path fragments.
- The generated variables are `MULTILIB_OPTIONS`, `MULTILIB_DIRNAMES`, `MULTILIB_REUSE`, and fixed `MULTILIB_MATCHES` aliases for legacy spellings like `mARC600` and `mA7`.

## Control flow
- The `BEGIN` block initializes parser state and comment-copy behavior.
- Comment lines are copied into the output header until the first blank line.
- Each `ARC_CPU` line records the CPU name, derives an architecture bucket, then optionally builds a reusable multilib mapping based on feature flags.
- The `END` block synthesizes the final `MULTILIB_*` makefile variables and prints them only when `FORMAT == "Makefile"`.
- Unknown CPU flags are treated as hard errors: the script prints a diagnostic to stderr and exits with status 1.

## Dependencies
- Assumes the input format and tokenization of `arc-cpu.def`.
- Depends on the set of `FL_*` names remaining synchronized with ARC CPU definitions.
- Intended for GCC build-time tooling rather than runtime compilation.

## Integration points
- Feeds generated content into ARC build files such as `t-multilib`, as documented in the script comments.
- Encodes how high-level CPU definitions become directory names and reuse rules for the ARC multilib build.
- Its legacy aliases keep older command-line spellings compatible with generated multilib layouts.

## Risks
- The script has a closed mapping for feature flags, so adding a new flag to `arc-cpu.def` without updating this script will fail generation.
- The architecture normalization from `"6xx"` to `601` is domain-specific and easy to miss when changing ARC CPU naming conventions.
- Because the output is generated text, subtle format regressions can break GCC makefile parsing without obvious compiler source errors.

## Test/build signals
- Primary signals are successful multilib fragment generation and successful GCC multilib builds that consume the output.
- Negative tests are valuable: a newly added `FL_*` token should intentionally fail generation until the mapping is updated here.
