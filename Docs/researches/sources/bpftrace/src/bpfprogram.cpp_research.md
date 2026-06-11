# Research: sources/bpftrace/src/bpfprogram.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfprogram.cpp`
- Purpose: wraps a single libbpf program and configures type, attach type, attach target, and autoattach/autoload flags from probe metadata.
- Important symbols: `BpfProgram::set_prog_type`, `set_expected_attach_type`, `set_attach_target`, `set_no_autoattach`, `set_no_autoload`, `fd`, `bpf_prog`.
- Dependencies: probe metadata, `progtype()` from `attached_probe`, `BPFfeature`, `BTF`, config, optional owned `util::FD` for target BPF program IDs.
- Integration role: per-program preparation layer invoked before object load by `BpfBytecode`.
- Risks:
  - Correct expected attach type is essential for fentry/fexit/iter/rawtracepoint and multi-probe modes.
  - Missing BTF can disable autoload instead of hard-failing depending on `config.missing_probes`.
  - `usdt` can be marked `BPF_TRACE_UPROBE_MULTI` in expected-attach-type setup, which is a non-obvious reuse path.
