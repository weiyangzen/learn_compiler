# Research: sources/bpftrace/src/required_resources.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/required_resources.h`
Purpose: defines the serialized runtime metadata bundle that accompanies compiled bpftrace programs. Important symbols/configuration: `RuntimeErrorId`, `PrintfSeverity`, `SourceLocation`, `SourceInfo`, `RuntimeErrorInfo`, and the large `RequiredResources` aggregate covering async call metadata, scratch-buffer sizing, map/probe metadata, global vars, runtime error tables, and probe classification vectors. Dependencies: AST locations/calls, formatting/types/map metadata, globals, probe definitions, cereal, and BPF helper IDs. Integration: this is the handoff schema between analysis/codegen and runtime execution or remote replay. Risks/study notes: the `serialize()` method archives only a subset of fields visible on the class, so any omitted buffer-sizing or metadata fields will not survive `save_state()`/`load_state()` and must be treated as non-persisted state.
