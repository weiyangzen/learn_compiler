# Research: sources/bcc/src/cc/api/BPF.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/api/BPF.h`
Public header for the C++ API surface. It declares `USDT`, `BPF`, `open_probe_t`, many typed table accessors, probe/perf attach/detach methods, and helper validators for probe event naming. Dependencies are `BPFTable.h`, `bpf_module.h`, kernel `linux/bpf.h`, libbpf wrappers, and symbol APIs. Study notes: constructor ownership is centered on an internal `std::unique_ptr<BPFModule>`; table access is late-bound through `TableStorage`; and the API encodes BCC-specific behavior like uprobe-name sanitization and lazy build-symbol-cache creation.
