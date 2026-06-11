# Research: sources/bpf-next/include/kunit/attributes.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/kunit/attributes.h`
KUnit attribute-filtering interface. It defines `struct kunit_attr_filter` and exposes helpers to count filters, iterate to the next parsed filter, print suite/test attributes, and return a filtered suite copy. Risk/study note: the API uses mutable string parsing (`char **filters`, in-place traversal), so callers need to manage input buffer lifetime.
