# Research: sources/bpftrace/src/bpffeature.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpffeature.cpp`
- Purpose: probes kernel/libbpf capabilities by attempting minimal BPF loads/links and parsing verifier behavior.
- Important symbols:
  - `BPFnofeature::parse()` to disable features manually.
  - Low-level loaders: `try_load_`, `BPFfeature::try_load`, `try_load_btf`.
  - Capability tests: `detect_helper`, `kfunc_allowed`, `has_kfunc`, `detect_prog_type`, `instruction_limit`, `has_d_path`, `has_kprobe_multi`, `has_kprobe_session`, `has_uprobe_multi`, `has_iter`.
  - Reporting helpers: `try_create_link`, `tabulate`, `report`.
- Dependencies: raw BPF instruction macros, kernel version discovery, BTF IDs, tracefs, libbpf program/link creation.
- Integration role: runtime feature detection feeding later codegen and attach-path decisions.
- Risks:
  - Many checks depend on kernel error strings or specific errno values.
  - Feature detection sometimes uses intentionally failing operations (`expected_err` logic) to infer support; this is subtle but deliberate.
  - `BPFnofeature` is copied into `BPFfeature` by value, so disable flags are snapshot state.
