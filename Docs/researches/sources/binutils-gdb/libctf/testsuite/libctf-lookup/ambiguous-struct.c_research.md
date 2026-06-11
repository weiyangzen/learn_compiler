# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct.c`
- Opens the test binary, resolves `a_array`, drills into its element type, and prints the kind to verify ambiguous forward handling after deduplication.
- Uses `ctf_lookup_by_name`, `ctf_type_resolve`, and `ctf_array_info`. Study note: this is checking that dedup succeeds without spurious errors even when same-name forwards map to different completed structs.
