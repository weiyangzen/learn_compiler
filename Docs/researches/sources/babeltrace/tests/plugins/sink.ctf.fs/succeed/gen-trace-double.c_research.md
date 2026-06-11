# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-double.c

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-double.c`
- Purpose/key symbols: Generates a tiny CTF writer trace containing one event with a 64-bit floating-point payload field `dbl`.
- Dependencies/integration: Uses the legacy `babeltrace2-ctf-writer` API, big-endian byte order, and `common/assert.h`; consumed by sink round-trip tests.
- Risks/study notes: Exponent/mantissa digits are explicitly set to 11/53, so this tests double encoding rather than generic float support.
