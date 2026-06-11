# Research: sources/bpf-next/scripts/generate_rust_analyzer.py

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/generate_rust_analyzer.py`
- Purpose: generates `rust-project.json` for `rust-analyzer` from a kernel build tree.
- Important flow: reads generated rustc cfgs, constructs a crate graph for sysroot crates and in-tree Rust support crates, marks proc-macro crates with dylib paths, and adds generated-source crates (`bindings`, `uapi`, `kernel`) with `include_dirs` including `objtree`.
- Dependencies/config: uses `RUSTC` from the environment to query crate names and proc-macro filenames. Reads `scripts/Makefile` to include script crates and scans `samples`/`drivers` or `exttree` for Rust crate roots based on `Makefile`/`Kbuild`.
- Integration role: editor/tooling support only; the output JSON is not part of kernel runtime behavior.
- Risks/study notes: crate discovery is partly hard-coded and partly heuristic. The sysroot dependency graph is manually mirrored from Cargo metadata; that graph must be kept aligned with upstream Rust changes.
