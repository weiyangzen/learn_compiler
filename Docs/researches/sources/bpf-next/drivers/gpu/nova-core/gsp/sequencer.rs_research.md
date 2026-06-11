# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/sequencer.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/sequencer.rs`
Implements the pre-Hopper GSP CPU sequencer execution path. It receives a `RunCpuSequencer` message from `Cmdq`, parses variable-length commands from an `SBufferIter`-backed buffer into `GspSeqCmd`, and executes MMIO writes/polls/delays plus GSP/SEC2 falcon control operations.

Key symbols are `GspSequence`, `GspSeqCmd`, `GspSequencer`, `GspSeqIter`, and `GspSequencerParams`; dependencies are `Bar0`, `Falcon<Gsp>`, `Falcon<Sec2>`, `fw::*` payload accessors, and kernel poll/sleep/time helpers. Risks: parse failures in the iterator are logged and then stop iteration rather than surfacing directly, `RegStore` currently throws away the read value, error logging uses `seq_info.cmd_index` rather than a live execution index, and `CoreResume` is a tightly ordered boot-critical path.
