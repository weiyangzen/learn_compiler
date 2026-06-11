# Research: sources/babeltrace/tests/ctf-writer/test-ctf-writer.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/ctf-writer/test-ctf-writer.cpp`
- Purpose: very large Catch2 integration test for the legacy CTF writer C API, covering field types, clocks, event classes, streams, metadata, packet context/header customization, packet resizing, and trace emission.
- Key symbols/config: helper functions `append_simple_event()`, `append_complex_event()`, `packet_resize_test()`, `test_empty_stream()`, `test_custom_event_header_stream()`, `test_instantiate_event_before_stream()`, `append_existing_event_class()`; global `current_time` and `packet_resize_test_length`; `TEST_CASE("CTF writer: full")` builds a writer, configures environment fields and clock properties, writes events, flushes metadata, and optionally uses `TEST_CTF_WRITER_TRACE_DIR` / `PACKET_RESIZE_TEST_LENGTH`.
- Dependencies/integration/risks: depends on the deprecated `babeltrace2-ctf-writer/*` API, `glib`, POSIX headers, `common.h`, and Catch2. This file is ABI-heavy and reference-count-heavy; study ownership patterns (`bt_ctf_object_put_ref`) and “frozen after instantiation” assertions. It doubles as a regression harness for emitted trace layout and writer state-machine rules.
