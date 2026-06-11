# Research: sources/bpf-next/io_uring/io-wq.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/io-wq.h`
- Purpose: internal io-wq API and flag definitions.
- Important symbols: work flags (`IO_WQ_WORK_CANCEL`, `HASHED`, `UNBOUND`, `CONCURRENT`), `enum io_wq_cancel`, `struct io_wq_hash`, creation/teardown APIs, and `io_wq_current_is_worker()`.
- Integration: provides the contract between core io_uring request code and the worker-pool implementation; also exposes scheduler hook entry points behind `CONFIG_IO_WQ`.
