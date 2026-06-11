# Research: sources/bpf-next/tools/perf/tests/shell/test_uprobe_from_different_cu.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_uprobe_from_different_cu.sh`
Regression test for adding a probe to a function defined in a different compilation unit, even with LTO on one object. It builds a small multi-file C program with `foo` declared in a header and defined in another TU, then checks `perf probe -x <binary> --funcs foo` and `perf probe -x <binary> foo` succeed. Dependencies are `perf probe`, root, gcc, and local temp compilation. Integration role is probe-resolution coverage across CU boundaries. Risk is build-toolchain dependence.
