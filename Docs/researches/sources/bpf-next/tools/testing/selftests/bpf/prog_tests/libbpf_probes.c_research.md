# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libbpf_probes.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libbpf_probes.c`
Purpose: tests libbpf feature-probing helpers against kernel BTF-enumerated program/map types and a few helper availability combinations. Important symbols are `test_libbpf_probe_prog_types()`, `test_libbpf_probe_map_types()`, and `test_libbpf_probe_helpers()` with explicit cases like `ktime_get_coarse_ns` and `sys_bpf`. Dependencies: `/sys/kernel/btf/vmlinux`, BTF parsing, and libbpf probe APIs. Risks/study notes: coverage is intentionally dynamic over kernel enums, so it guards string/enum drift in libbpf feature probing.
