# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/source.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/source.py`
CLI subcommand emitting client or server C source. It parses/transforms once, then for `server` emits passthrough+decoders followed by encoders; for `client` it emits passthrough+encoders followed by decoders, using `set_xdr_enum_validation()` to control enum decoder checks. Integration role: source counterpart to declaration/definition header generators. Risk: peer support is hardcoded to `server`/`client`, and client-side TODO notes missing PROC macros.
