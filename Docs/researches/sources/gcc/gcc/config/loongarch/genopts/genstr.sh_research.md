# Research: sources/gcc/gcc/config/loongarch/genopts/genstr.sh

## Purpose
This shell script is the main generator entry point for LoongArch option-string artifacts. It emits either a C header, a generated `.opt` file body, or ISA-evolution outputs by delegating to embedded AWK code and `gen-evolution.awk`.

## Important APIs/Data Structures
- Shell functions:
  - `gen_defines`
  - `gen_options`
  - `main`
- External inputs:
  - `loongarch-strings`
  - `loongarch.opt.in`
  - `isa-evolution.in`
  - `gen-evolution.awk`
- Supported commands:
  - `header`
  - `opt`
  - `evolution_h`
  - `evolution_c`
  - `evolution_def`

## Control Flow
- Startup changes the working directory to the script’s own directory with `cd "$(dirname "$0")"`.
- `main` dispatches on `$1`:
  - `evolution_h`, `evolution_c`, and `evolution_def` run `awk -v header_p=<mode> -f gen-evolution.awk isa-evolution.in`
  - `header` runs `gen_defines`
  - `opt` runs `gen_options`
  - any other command prints an error and exits with status 1
- `gen_defines` flow:
  - prints a generated-file header
  - uses AWK over `loongarch-strings` to emit `#define KEY "VALUE"` lines while ignoring comments
  - uses AWK over `isa-evolution.in` to emit `OPTSTR_<FEATURE>` string macros
- `gen_options` flow:
  - prints a generated `.opt` banner
  - loads `loongarch-strings` into an AWK map and substitutes `@@KEY@@` placeholders in `loongarch.opt.in`
  - appends option definitions synthesized from `isa-evolution.in`, each producing an `m<feature>` option and a `Target Mask(ISA_<FEATURE>) Var(la_isa_evolution)` stanza with comment text

## Dependencies
- POSIX shell, `awk`, and local generator input files in the same directory.
- `gen-evolution.awk` for the `evolution_*` modes.
- GCC option-generation conventions for `.opt` file syntax and generated header content.

## Integration Points
- Serves as the wrapper script that a build system can invoke to regenerate LoongArch string and option artifacts.
- Bridges two data sources:
  - `loongarch-strings` for symbolic string constants and template substitution
  - `isa-evolution.in` for feature-option synthesis
- Produces artifacts that feed both compile-time headers and GCC’s option parser metadata.

## Risks
- The script relies on relative-path locality after `cd`; moving inputs or invoking from unexpected layouts will break generation.
- Placeholder substitution silently maps unknown `@@KEY@@` to empty strings if the key is absent in `loongarch-strings`, which can corrupt generated `.opt` output without a hard failure.
- The usage error message omits `evolution_def` from the advertised command list even though `main` supports it, which is a minor maintenance mismatch.
- Input parsing is whitespace-based and unvalidated, so malformed source tables can generate broken artifacts.

## Test/Build Signals
- Running the script in each mode should produce deterministic text output with generated-file banners.
- Build systems likely use regeneration checks comparing committed generated files to script output.
- Failures would surface either as script exit status 1 for bad commands or later GCC build errors if generated artifacts are malformed.
- The script itself has no automated validation or smoke-test path.
