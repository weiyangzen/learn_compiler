# Research: sources/automake/GNUmakefile

## Purpose
This maintainer-only GNU make entrypoint gates normal builds versus bootstrapping. In configured trees it includes the generated `Makefile` plus maintainer fragments; in unconfigured trees it only permits `make bootstrap` and turns every other target into a hard error.

## Important APIs/data structures
- GNU make variables drive state: `MAKECMDGOALS`, `config-status`, `srcdir`, `old-configure-flags`, `configure-flags`, and `BOOTSTRAP_CONFIGURE_FLAGS`.
- The public target is `bootstrap`; `restart` is a relay target that re-invokes user-specified goals after a successful bootstrap.
- The file depends on GNU make conditionals (`ifeq`, `ifdef`, `filter`, `wildcard`) rather than portable make syntax.

## Control flow
The file first checks whether `bootstrap` is among requested goals. Without it, it insists on an existing `Makefile`, then includes `Makefile`, `maintainer/maint.mk`, and `maintainer/syntax-checks.mk`. With `bootstrap`, it optionally extracts `srcdir` and prior configure flags from `config.status`, runs `./bootstrap`, reruns `configure` with preserved flags plus overrides, then executes `make clean` and a focused `make check TESTS=t/get-sysconf`. If the user requested additional goals, those goals depend on `restart`, which serializes re-bootstrap before re-invocation.

## Dependencies
- Requires GNU make semantics.
- Shells out to `config.status`, `./bootstrap`, `configure`, and recursive `make`.
- Pulls in generated `Makefile` and maintainer fragments from `maintainer/`.

## Integration points
This is the bridge between Automake's developer workflow and the generated build system. It preserves configuration state across re-bootstrap, prevents stale generated files from being reused after branch switches, and funnels post-bootstrap testing into the regular `make check` harness.

## Risks
- Re-bootstrap logic assumes `config.status --file=-` and `--config` behave consistently; breakage there will block developers before the regular build starts.
- The file intentionally bypasses automatic remake rules to avoid inconsistent trees, so any missing regeneration step in `bootstrap` becomes a manual failure later.
- The hard stop for unconfigured non-bootstrap targets is correct for maintainers but can surprise tooling that probes targets before configuration.

## Test/build signals
- Positive signals are explicit: successful `./bootstrap`, `configure`, `make clean`, and `make check TESTS=t/get-sysconf`.
- Negative signals are the warning/error pair about missing `Makefile` and the fatal error when non-bootstrap targets are run in an unconfigured tree.
