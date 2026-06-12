# Research: sources/gcc/gcc/testsuite/go.test/test/bench/garbage/Makefile

## Purpose
This Makefile builds and times a small set of Go garbage/benchmark programs. It is infrastructure for running simple performance-oriented test binaries under the Go testsuite subtree.

## Important APIs/Data Structures
- Variable `ALL` listing `parser`, `peano`, `tree`, and `tree2`.
- Pattern rule `%: %.go` invoking `go build $*.go stats.go`.
- Pattern rule `%.bench: %` running `time ./<binary>`.
- Targets `all`, `bench`, and `clean`.

## Control Flow
- `make all` builds each listed binary with its program source plus shared `stats.go`.
- `make bench` expands to `.bench` targets that execute each built binary under `time`.
- `make clean` removes the generated executables.

## Dependencies
- Requires the Go toolchain and the corresponding `.go` sources in the same directory.
- Relies on `stats.go` being a shared build input for each benchmark.
- Uses standard `make` and shell `time`.

## Integration Points
- Connects the Go testsuite benchmark programs to a uniform build/run workflow.
- Encodes the expected source layout: one main file per benchmark plus shared support code.

## Risks
- The pattern rule assumes `go build <prog>.go stats.go` is sufficient; package layout changes would break it.
- `time` output format is shell-dependent, so benchmark capture is informal rather than machine-stable.
- No dependency tracking beyond simple filename conventions.

## Test/Build Signals
- The signal is successful build of all four binaries and their ability to execute.
- Because this is under `bench/garbage`, the emphasis is runtime/performance smoke testing rather than pass/fail assertions in source.
