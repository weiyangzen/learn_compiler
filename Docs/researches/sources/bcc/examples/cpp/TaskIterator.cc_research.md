# Research: sources/bcc/examples/cpp/TaskIterator.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/TaskIterator.cc`
- Purpose: example of the generic BPF task iterator dumping all threads.
- Important symbols/deps: embedded BPF defines `struct bpf_iter__task` manually and writes `(tid,comm)` records using `bpf_seq_write`; userspace loads the tracing program, attaches with `bcc_iter_attach`, creates an iterator FD, and decodes streamed records.
- Integration/risk/study: another iterator ABI demo; like the socket-storage iterator, it assumes record boundaries may split across reads and handles leftovers explicitly.
