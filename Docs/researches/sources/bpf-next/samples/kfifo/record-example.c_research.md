# Research: sources/bpf-next/samples/kfifo/record-example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kfifo/record-example.c`
- Purpose: variable-length record FIFO sample using `STRUCT_KFIFO_REC_1` / `kfifo_rec_ptr_1`.
- Key symbols: `testfunc()` enqueues `"hello"` and a sequence of increasing-length strings, uses `kfifo_peek_len()`, `kfifo_out_peek()`, `kfifo_skip()`, and validates FIFO record order against `expected_result[]`.
- Dependencies/integration: procfs read/write exposure mirrors the other kfifo samples, but FIFO semantics are record-oriented.
- Risks/study notes: sample is valuable for understanding the record-prefix variants and their 1-byte length limit; as with the other proc samples, it exposes raw FIFO contents rather than a structured text protocol.
