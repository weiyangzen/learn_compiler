# Research: sources/automake/lib/missing

## Purpose
`missing` is a wrapper that lets configure and generated rules invoke maintainer-only tools with better diagnostics when those tools are absent or too old. It turns raw `command not found` failures into actionable advice.

## Important APIs/Data Structures
- Special entry points include `--is-lightweight` for configure-time probing and `--run` for backward compatibility with older Automake call conventions.
- Helper functions `program_details` and `give_advice` map tool names to project-modification guidance and installation hints.
- Exit-status interpretation is part of the API: `63` means "probably too old", `127` means missing program, and other failures are propagated unchanged.
- The supported-tool whitelist includes `aclocal`, `autoconf`, `automake`, `autoheader`, `autom4te`, `autoreconf`, `bison`, `flex`, `help2man`, `lex`, `makeinfo`, `perl`, and `yacc`.

## Control Flow
- The script first handles help/version/lightweight probes, then executes the requested program verbatim.
- If the program succeeds, it exits 0 immediately.
- For `--version` or `--help` probes it returns the underlying status directly, enabling detection usage in configure scripts.
- Otherwise it classifies failure as missing or too old, normalizes the program name with `sed`, emits advisory text, and exits with the original failing status.

## Dependencies
- External tools are the invoked maintainer program, `perl` for some advice text, and `sed` for program-name normalization and output indentation.
- `m4/missing.m4` depends on this file and probes `--is-lightweight` to decide whether it is modern enough.
- Packaged and installed as an executable helper by `lib/local.mk`.

## Integration Points
- `AM_MISSING_HAS_RUN` and `AM_MISSING_PROG` in `sources/automake/m4/missing.m4` synthesize variables like `ACLOCAL`, `AUTOCONF`, and `MAKEINFO` around this wrapper.
- `m4/lex.m4` uses the wrapper to replace `LEX=:` with a better fallback (`${am_missing_run}flex`).
- Downstream generated configure scripts and maintainer rules are the main callers.

## Risks
- Advice quality depends on the program-name normalization rules; unknown tools degrade to generic guidance.
- Because non-63/non-127 failures are passed through unchanged, it does not help with genuine tool bugs, only absence/version mismatch.
- Old projects may still rely on `--run`, so compatibility changes there would have broad fallout.

## Test/Build Signals
- Configure-time signal comes from `AM_MISSING_HAS_RUN`, which calls `missing --is-lightweight`.
- Runtime signal is a warning-prefixed advisory on stderr while preserving the original status code.
- `lib/local.mk` verifies it is installed as an executable helper.
