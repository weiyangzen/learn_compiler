# Research: sources/bpf-next/tools/lib/bpf/libbpf_probes.c

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf_probes.c`
- Purpose: implements runtime feature probing for program types, map types, helpers, kernel version quirks, and raw BTF loading.
- Important symbols/configuration: `get_kernel_version()` with Ubuntu/Debian-specific parsing, `probe_prog_load()`, `libbpf_probe_bpf_prog_type()`, `libbpf_probe_bpf_map_type()`, `libbpf_probe_bpf_helper()`, `libbpf__load_raw_btf*()`, and `load_local_storage_btf()`.
- Dependencies: public `bpf.h` syscall wrappers, `libbpf_internal.h`, Linux BTF/filter/version headers, `uname`, `/proc/version_signature`, and distro-specific kernel version formats.
- Integration role: backs the public probe APIs in `libbpf.h`; it also supports internal feature detection workflows that need minimal synthetic programs/maps/BTF payloads.
- Risks: probing is heuristic and verifier-message-dependent in places. Helper support detection parses verifier strings; some program types are intentionally unsupported for probing; distro kernel version parsing is format-sensitive.
- Study notes: this file shows libbpf’s pragmatic strategy: build the smallest valid object for each feature, load/create it, and interpret success or specific expected failures as support signals.
