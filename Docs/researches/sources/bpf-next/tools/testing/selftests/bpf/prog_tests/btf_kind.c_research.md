# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_kind.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_kind.c`
Purpose: validates new BTF kind-layout metadata encoding in headers and permissive decoding of previously unrecognized kinds when layout descriptors are present.

Important symbols/configuration: `test_btf_kind_encoding()` checks `btf_header.layout_off/layout_len` when `btf_new_opts.add_layout` is toggled. `test_btf_kind_decoding()` hand-edits raw BTF, injects an extra `btf_layout` entry for `NR_BTF_KINDS`, rewrites a typedef’s `info` kind field, and verifies parsing behavior under different `info_sz`/`elem_sz` settings.

Dependencies/integration: relies on libbpf raw BTF layout support, direct header/type mutation, and temp-file reparse via `btf__parse_raw()`.

Risks: this is very serialization-format sensitive and assumes exact internal placement of the target typedef within the raw type section. Any change to empty-BTF layout, `NR_BTF_KINDS`, or raw packing can invalidate offsets.

Study notes: the core design being tested is forward-compatible parsing through explicit per-kind layout descriptors, including skipping opaque per-type payloads.
