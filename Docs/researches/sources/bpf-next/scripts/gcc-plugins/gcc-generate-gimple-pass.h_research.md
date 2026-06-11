# Research: sources/bpf-next/scripts/gcc-plugins/gcc-generate-gimple-pass.h

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-gimple-pass.h`
Preprocessor template that emits a `gimple_opt_pass` subclass, its `pass_data`, and a `make_<pass>_pass()` factory from `PASS_NAME` plus optional `NO_*`, `PROPERTIES_*`, and `TODO_FLAGS_*` defines. It reduces per-pass boilerplate and is meant to be included, expanded once, then self-cleaned via `#undef`. It depends on `gcc-common.h` types such as `pass_data`, `gimple_opt_pass`, and global `g`. Visible risk: the `NO_EXECUTE` conditional structure is fragile and appears to entangle class closing/factory emission, so that path is worth verifying before relying on it.
