# Research: sources/bpftool/src/feature.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/feature.c`
- Purpose: implements `bpftool feature probe` and `list_builtins`, combining kernel config parsing, procfs/sysctl inspection, and live libbpf-based capability probes for program types, map types, helpers, and selected ISA/verifier features.
- Important symbols/config: `probe_component` selects kernel-wide vs device-offload probing; `full_mode` controls noisy helper tests; `define_prefix` switches output into C macro generation mode; `handle_perms()` enforces privilege requirements, optionally dropping caps for explicit `unprivileged` runs.
- Dependencies/integration: uses `read_kernel_config()` from `common.c`, libbpf probe helpers (`libbpf_probe_bpf_prog_type`, `...map_type`, `...helper`), direct `bpf_prog_load()`/`bpf_map_create()` for special cases, and optional libcap when compiled with `USE_LIBCAP`.
- Risks/study notes: `supported_types[128]` assumes enum space stays within 128 entries; JSON numeric rendering in `print_kernel_option()` appears wrong because parsed values are newline-trimmed earlier but the integer path checks `*endptr == '\n'`; probe results are environment-sensitive and can fail due to privilege or device-firmware behavior rather than pure kernel feature absence.
