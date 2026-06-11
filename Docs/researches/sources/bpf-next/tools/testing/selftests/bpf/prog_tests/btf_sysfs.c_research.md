# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sysfs.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sysfs.c`
Purpose: validates mmap and protection properties of sysfs-exposed kernel BTF blobs and reparses them directly from mapped memory.

Important symbols/configuration: `test_btf_mmap_sysfs()` checks page size, file size rounding, rejects writable/shared/oversized mmaps, verifies read-only private mapping, ensures `mprotect` cannot make the mapping writable/executable, checks page-tail zero padding, and finally parses via `btf__new_split(raw_data, btf_size, base)`.

Dependencies/integration: uses `/sys/kernel/btf/vmlinux`, `mmap`, `mprotect`, and libbpf BTF parsing. `base` is `NULL` in the only call site, so the parse is of a standalone BTF blob.

Risks: very kernel/filesystem specific; mmap permission semantics and sysfs implementation details are under test. Cleanup unmaps only `btf_size`, not rounded `end`, matching the chosen mapping length in the successful path.

Study notes: effectively tests the ABI expectations for zero-copy consumption of sysfs BTF.
