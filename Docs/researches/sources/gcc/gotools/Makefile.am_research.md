# Research: sources/gcc/gotools/Makefile.am

## Purpose
`sources/gcc/gotools/Makefile.am` is the maintainer-owned Automake source for the `gotools` subtree. It defines how GCC’s Go tool executables are built, installed, and tested against the freshly built `libgo` environment, and it is the source from which `Makefile.in` is regenerated.

## Important APIs/data structures
- Automake variables organize build behavior: `bin_PROGRAMS`, `noinst_PROGRAMS`, `man_MANS`, `MOSTLYCLEANFILES`, `ACLOCAL_AMFLAGS`, and the `if NATIVE` conditional.
- Toolchain path variables such as `libgodir`, `LIBGODEP`, `LIBGOTOOL`, `GOCOMPILER`, `GOCFLAGS`, `AM_GOCFLAGS`, `AM_LDFLAGS`, and `GOLINK` define how Go tools are linked against the just-built runtime and support libraries.
- Source lists are split by tool: `go_cmd_go_files`, `go_cmd_gofmt_files`, `go_cmd_cgo_files`, `go_cmd_vet_files`, `go_cmd_buildid_files`, and `go_cmd_test2json_files`.
- Generated helper artifacts include `zdefaultcc.go`, wrapper scripts `check-gccgo` and `check-gcc`, transient test workspaces, and DejaGNU-style summary files `gotools.sum` and `gotools.log`.
- Environment bundles `CHECK_ENV` and `ECHO_ENV` are effectively the runtime configuration structure for the test harness.

## Control flow
- The file begins by deriving installation layout and compiler-selection variables, including a branch on `if NATIVE` that decides whether to use the newly built compiler or an existing host Go compiler.
- Build rules for `zdefaultcc.go` synthesize default compiler paths into a small generated Go source file, updating it through `move-if-change` to avoid needless rebuild churn.
- Under `if NATIVE`, the makefile declares installable tools (`go`, `gofmt`) and non-installed helper tools (`cgo`, `vet`, `buildid`, `test2json`), then links each executable directly from curated Go source lists plus `libgotool`/`libgo`.
- `install-exec-local` and `uninstall-local` extend Automake’s default install flow by placing the helper tools under `$(libexecdir)/gcc/$(target_noncanonical)/$(gcc_version)`.
- Test setup targets create wrapper scripts around the freshly built compilers so tests resolve the in-tree `libgo` and `libstdc++` rather than the system runtime.
- `CHECK_ENV` exports a full execution environment for the new `go` tool, including `PATH`, `GCCGO`, `CC`, `GCCGOTOOLDIR`, `LD_LIBRARY_PATH`, `GOROOT`, and `GOCACHE`.
- The individual `check-*` targets stage miniature workspaces and then run `go test` or `gotest` over `cmd/go`, `runtime`, `misc/cgo/test`, `misc/cgo/testcarchive`, `cmd/vet`, and `embed/internal/embedtest`.
- The top-level `check` target merges per-suite logs into `gotools.sum` and `gotools.log`, rewrites `SKIP` to `UNTESTED`, counts pass/fail totals, records the compiler version, and exits nonzero when failures are present.
- The `else` branch under `if NATIVE` intentionally leaves install hooks empty, documenting that non-native support is incomplete and should rely on a prebuilt host compiler later.

## Dependencies
- Depends on Automake conditionals supplied by `configure`, especially `NATIVE`.
- Requires the surrounding GCC Go runtime tree: `../$(target_noncanonical)/libgo`, `../libgo/go`, `../libgo/misc`, `../move-if-change`, `../match.sh`, and `../testsuite/gotest`.
- Expects toolchain variables from configuration and the toplevel build, including `GCC_FOR_TARGET`, `GOC`, `GOC_FOR_TARGET`, `XGCC_FLAGS_FOR_TARGET`, `program_transform_name`, `NET_LIBS`, and standard install vars.
- Pulls source material from vendored Go tree locations like `cmd/go`, `cmd/gofmt`, `cmd/cgo`, `cmd/vet`, runtime sources, and `golang.org/x/*` vendored modules.

## Integration points
- Regenerates into `Makefile.in`, which is what configure actually instantiates during a build.
- Links directly against the newly built `libgo.la` and `libgotool.a`, making this subtree a consumer of the in-tree Go runtime rather than an independent Go build.
- Exports helper executables into GCC’s libexec hierarchy so other GCC-go workflows can find `cgo`, `vet`, `buildid`, and `test2json` next to the target-specific compiler.
- The `check` target emits DejaGNU-style summaries, integrating gotools testing into GCC’s broader test/result conventions even though the actual execution uses `go test`.

## Risks
- The native-only path contains the real behavior; the non-native branch is mostly a placeholder, so cross-build expectations can be easy to overestimate.
- Test harness correctness depends on many environment variables being kept in sync. The comment explicitly warns that `CHECK_ENV` and `ECHO_ENV` must change together.
- `zdefaultcc.go` bakes compiler path assumptions into the built tools; install-layout or transform-name changes can subtly affect downstream tool behavior.
- The makefile copies curated subsets of the Go tree into temporary GOPATH/module layouts. If upstream Go package structure changes, these staging rules can break before compile errors clearly identify why.

## Test/build signals
- `MOSTLYCLEANFILES` and `mostlyclean-local` enumerate the transient products the subtree expects to generate during normal build/test activity.
- `GOTOOLS_TEST_TIMEOUT = 1200` is an explicit signal that the maintainers expect long-running test suites and want deterministic timeout behavior.
- The `check` target’s aggregation of `gotools.sum` and `gotools.log` is the primary build-system evidence that tests ran in the expected GCC style.
- The final `grep '^FAIL' gotools.sum` gate makes test failures authoritative for the make result, rather than leaving logs for manual inspection only.
