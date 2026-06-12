# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/workflows/main.yml

## Purpose
This is the primary CI workflow for the vendored `stdcompat` package. It validates three build modes across multiple OCaml versions and operating systems.

## Important APIs/Data Structures
- Trigger conditions:
  pushes to `main`,
  pull request events `opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`.
- Job `build-ubuntu`:
  matrix over builders `dune`, `make`, `make-no-magic`
  and OCaml 4.11.x through 5.3.x.
- Job `build-macos-and-windows`:
  matrix over `macos-latest` and `windows-latest`,
  builders `dune`, `make`, `make-no-magic`,
  and OCaml 4.14.x through 5.3.x.
- Shared steps:
  checkout,
  setup OCaml,
  run `.github/scripts/build-${builder}.sh` inside `opam exec`.
- Commented historical job:
  containerized Ubuntu run for an OCaml 5 alpha image using `build-in-docker.sh`.

## Control Flow
- Workflow triggers expand matrix jobs across builders, compilers, and operating systems.
- Each matrix leg reuses the same script naming convention to dispatch to the correct build path.
- `fail-fast: false` preserves full matrix visibility even when some combinations fail.

## Dependencies
- GitHub Actions infrastructure and `ocaml/setup-ocaml`.
- Local scripts under `.github/scripts/`.
- Working Dune and Autotools entry points in the repo.

## Integration Points
- Central CI policy for the packaged subtree.
- Connects builder-specific shell scripts to runner-specific environments through a stable matrix schema.

## Risks
- The matrix is large, so CI cost and runtime can be significant.
- Divergence between `dune`, `make`, and `make-no-magic` paths can produce builder-specific breakages that require separate maintenance.
- The commented container job suggests prior special handling for prerelease compilers that is no longer active.

## Test/Build Signals
- This workflow is the main compatibility signal for the vendored package.
- It covers both build and test execution because the invoked scripts run `dune runtest` or `make test`.
