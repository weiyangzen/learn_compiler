# Research: sources/gcc/gcc/d/lang-specs.h

## Purpose
`lang-specs.h` contributes D language entries to GCC's driver `default_compilers` table. It tells the driver which file suffixes select the D frontend and how the `@d` spec invokes the D compiler proper.

## Important APIs/data structures
- Three suffix registrations map `.d`, `.dd`, and `.di` to the `@d` language spec.
- The `"@d"` spec string defines the command-line recipe used by the driver to invoke `d21` with GCC common options and D-specific dependency/header/JSON output flags.
- Embedded spec fragments forward:
  - include-path and preprocessing options (`%I`, `%{I*}`, `%{J*}`, `%{nostdinc}`);
  - header generation options (`%{H}`, `%{Hd*}`, `%{Hf*}`);
  - dependency output options (`%{MD:-MD %b.deps}`, `%{MMD:-MMD %b.deps}`, `%{M}`, `%{MM}`, `%{MF*}`, `%{MG}`, `%{MP}`, `%{MQ*}`, `%{MT*}`);
  - JSON output flags (`%{X:-Xf %b.json}`, `%{Xf*}`);
  - assembly invocation unless `-fsyntax-only` is active (`%(invoke_as)`).

## Control flow
At GCC driver startup, this file's initializer fragments become part of the `default_compilers` array. When the driver sees a D-related suffix, it chooses `@d`. The spec then expands into a `d21` frontend invocation, forwards relevant driver options, and conditionally invokes the assembler when the compilation is not syntax-only. There is no imperative control flow here; the spec language is the control-flow mechanism.

## Dependencies
- Consumed by GCC driver code (`gcc.cc` per the comment).
- Depends on GCC spec-language features such as `%{...}` conditionals, `%i`, `%b`, and named specs like `%(cc1_options)` and `%(invoke_as)`.
- Implicitly depends on the D frontend executable being named `d21` in this toolchain configuration.

## Integration points
- Integrates the D frontend with GCC's multi-language driver model.
- Connects D-specific dependency and JSON/header emission options to the common driver pipeline.
- The `.di` mapping matters for D interface files, while `.dd` preserves support for alternate D suffix usage.

## Risks
- Driver spec strings are compact and fragile; a typo can break all D invocations before frontend code runs.
- The hardcoded `d21` executable name couples this file to frontend versioning/packaging conventions.
- Output file defaults like `%b.deps` and `%b.json` are build-system visible and can silently change tooling expectations if modified.

## Test/build signals
- Any GCC driver smoke test that compiles a `.d`, `.dd`, or `.di` file exercises this file.
- Failures show up as misrouted language selection, missing dependency outputs, bad assembler invocation, or dropped D-specific flags.
- A useful sanity check is `gcc -### file.d`-style driver output inspection to verify spec expansion without depending on later compile phases.
