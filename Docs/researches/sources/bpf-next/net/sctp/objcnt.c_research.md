# Research: sources/bpf-next/net/sctp/objcnt.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/objcnt.c`
Purpose: debug-only object allocation counters exported through procfs.

- `SCTP_DBG_OBJCNT(...)` instantiates counters for sockets, endpoints, transports, associations, bind addresses/buckets, chunks, addr records, datamsg objects, and keys.
- `sctp_dbg_objcnt[]` is the printable registry that maps labels to atomics.
- `sctp_objcnt_seq_*` implements a simple `seq_file` iterator over the fixed counter array.
- `sctp_dbg_objcnt_init()` creates `/proc/net/sctp/sctp_dbg_objcnt` under the per-net SCTP proc directory.
- Dependencies: procfs/seq_file and macros/types from `net/sctp/sctp.h`.
- Integration role: observability only; no protocol behavior changes.
- Risks: none in fast path, but visibility depends on other codepaths actually instrumenting alloc/free sites with the matching macros.
- Study notes: useful when tracking leaks or lifecycle mismatches alongside the transport/endpoint refcount-heavy code in `input.c` and `outqueue.c`.
