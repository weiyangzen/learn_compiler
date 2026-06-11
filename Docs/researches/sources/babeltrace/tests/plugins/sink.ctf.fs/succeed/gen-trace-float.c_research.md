# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-float.c

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-float.c`
- Purpose/key symbols: Same pattern as `gen-trace-double.c`, but generates a 32-bit floating-point payload field `flt` with value `-28.4751`.
- Dependencies/integration: Same old CTF writer dependency chain; used as generated input for sink round-trip coverage.
- Risks/study notes: Explicit 8/24 exponent/mantissa settings make this a focused float-encoding test asset.
