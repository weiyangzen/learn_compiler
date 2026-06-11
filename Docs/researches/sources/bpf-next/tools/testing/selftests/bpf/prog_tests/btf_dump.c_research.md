# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_dump.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_dump.c`
Purpose: validates BTF-to-C dumping and BTF type-data pretty-printing across many type classes, formatting modes, incremental state, strings, datasecs, type tags, and kernel-derived BTF.

Important symbols/configuration: `btf_dump_all_types()`, `test_btf_dump_case()`, `test_ctx`, `test_ctx__dump_and_compare()`, and the `TEST_BTF_DUMP_*` macro family drive most checks. `btf_dump_test_cases[]` maps fixture objects to expected source snippets embedded in their `.c` files. Flags under test include `BTF_F_COMPACT`, `BTF_F_NONAME`, `BTF_F_ZERO`, and `emit_strings`.

Dependencies/integration: uses libbpf dump APIs (`btf_dump__new`, `btf_dump__dump_type`, `btf_dump__dump_type_data`), kernel BTF via `libbpf_find_kernel_btf()`, ELF/object fixtures, and shell tools (`awk`, `diff`) for golden-output comparison. `test_btf_dump()` is the selftest entry.

Risks: output expectations are intentionally exact, so formatting changes in libbpf can cause broad failures. Some tests depend on host/compiler details (`__int128` naming variants, libc `open_memstream`, kernel BTF contents). The `system(diff_cmd)` path also assumes shell/tool availability.

Study notes: this is the central executable spec for libbpf’s dump layer. The incremental test is particularly useful because it verifies dumper state reuse and name conflict resolution, not just one-shot rendering.
