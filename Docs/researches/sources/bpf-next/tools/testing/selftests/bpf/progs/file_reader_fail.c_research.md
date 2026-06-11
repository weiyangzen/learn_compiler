# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/file_reader_fail.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/file_reader_fail.c`
Purpose: negative file-dynptr verifier tests for leaked file refs and wrong/absent dynptr types. Important symbols are globals `err`, `user_ptr`, and failing programs `on_nanosleep_unreleased_ref()`, `xdp_wrong_dynptr_type()`, `xdp_no_dynptr_type()`; integration is pure rejection testing with exact verifier messages.
