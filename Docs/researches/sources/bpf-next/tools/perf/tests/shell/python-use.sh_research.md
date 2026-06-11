# Research: sources/bpf-next/tools/perf/tests/shell/python-use.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/python-use.sh`
Verifies that Python can import the perf bindings. It sources `setup_python.sh`, locates a possible adjacent `python` module directory next to the `perf` binary, builds a small script dynamically, and checks for `success!` on stdout. Dependencies are `$PYTHON`, installed perf Python bindings, and optionally `$(dirname $(which perf))/python`. Integration role is packaging/runtime validation for the Python module load path. Risk is environment sensitivity around the selected interpreter and module location.
