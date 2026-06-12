# Research: sources/automake/lib/mdate-sh

## Purpose
`mdate-sh` prints file modification dates in a stable textual form for use by Texinfo and related build tooling. It exists to smooth over differences in `ls` output and shell environments.

## Important APIs/Data Structures
- Shell helper functions `error` and `mon_to_month` support message emission and month-name normalization.
- Runtime state tracks shell compatibility, `TIME_STYLE`, `ls` feature support, numeric-vs-text owner fields, and parsed date tokens.
- The script accepts exactly one file operand and emits a canonicalized date string rather than raw `ls` output.

## Control Flow
- Startup includes a zsh compatibility branch, then processes `--help` or `--version`.
- The script validates arity, probes whether `ls -L` and `ls -n` are supported, and selects parsing logic accordingly.
- It obtains a listing for the target file, normalizes locale- and format-sensitive month/time fields, and prints the date in a deterministic format.
- Error paths centralize through `error`, which makes invalid usage or unreadable file cases fail visibly.

## Dependencies
- External dependency is primarily `ls`; behavior also depends on shell portability and environment variables such as `TIME_STYLE`.
- Distributed as an auxiliary helper from Automake's lib set, often for Texinfo-related build flows.
- Uses no configure macros directly in the listed subset, but is packaged by `lib/local.mk`.

## Integration Points
- Included in `dist_script_DATA` by `sources/automake/lib/local.mk`.
- Commonly used by documentation or generated-file rules that need a portable "modification date" helper.
- Its output format is a contract for whatever consumer parses or embeds the date string.

## Risks
- Date parsing based on `ls` output is inherently locale- and implementation-sensitive, so odd platform variants are a maintenance hotspot.
- Environment variables like `TIME_STYLE` can destabilize output if not normalized, which is why the script explicitly probes around them.
- Any changes to emitted formatting can break downstream consumers that expect the historical string shape.

## Test/Build Signals
- The main runtime signal is deterministic date output for a known file across differing `ls` capabilities.
- Installation coverage comes from `lib/local.mk`, which ensures the script is distributed and executable.
- `--help` and `--version` give a lightweight smoke-test path for the wrapper itself.
