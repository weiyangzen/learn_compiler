# Research: sources/bpftrace/src/util/int_parser.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/int_parser.h`
Declares `OverflowError`, `NumberFormatError`, and `to_uint`/`to_int`. It provides the literal-parsing contract used by parsing code. Study note: the API returns `Result`, not `optional`, because error messaging is part of user diagnostics.
