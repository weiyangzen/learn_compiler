# Research: sources/bpf-next/include/kunit/assert.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/kunit/assert.h`
KUnit assertion data-model and formatting API. It defines assertion/expectation types, source locations, a family of concrete failed-assert payload structs (`kunit_fail_assert`, unary/binary/pointer/string/memory assertions), formatter prototypes, and a few CONFIG_KUNIT-only helpers for message printing and hexdumps. Study note: this header models failure serialization rather than the higher-level expectation macros users normally call.
