# Research: sources/bpf-next/tools/perf/Makefile

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/Makefile`
- Purpose: wrapper Makefile that delegates to `Makefile.perf` while auto-selecting parallelism and sanitizing passed variables.
- Important symbols/config: `JOBS` auto-detection, `FULL_O` canonicalization, `DEBUG` filtering, `print_msg`, `make` helper, special `clean` and build-test targets.
- Dependencies: GNU make, `getconf`/`grep`, repo `tests/make`.
- Integration role: top-level developer entrypoint for `tools/perf`.
- Risks/study notes: intentionally unexports `MAKEFLAGS`; only `DEBUG` is accepted from command line, other variables are normalized/dropped.
