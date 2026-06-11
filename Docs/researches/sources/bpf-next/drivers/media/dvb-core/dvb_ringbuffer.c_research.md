# Research: sources/bpf-next/drivers/media/dvb-core/dvb_ringbuffer.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvb_ringbuffer.c`
Purpose: generic DVB ring buffer utility with byte-stream and packetized access helpers, including user-copy variants and disposal-aware packet iteration.

Important symbols/configuration:
- Core fields expected in `struct dvb_ringbuffer`: `pread`, `pwrite`, `data`, `size`, `error`, wait queue, spinlock.
- Packet markers: `PKT_READY`, `PKT_DISPOSED`.
- APIs: `dvb_ringbuffer_init`, `empty`, `free`, `avail`, `flush`, `reset`, `read[_user]`, `write[_user]`, `pkt_write`, `pkt_read[_user]`, `pkt_dispose`, `pkt_next`.
- Packet header format is implicit: 2-byte length + 1-byte status (`DVB_RINGBUFFER_PKTHDRSIZE` from header).

Dependencies:
- Header macros from `<media/dvb_ringbuffer.h>` such as `DVB_RINGBUFFER_WRITE_BYTE`, `PEEK`, `SKIP`.
- Kernel memory barriers (`smp_load_acquire`, `smp_store_release`, `READ_ONCE`) for single-reader/single-writer style coordination.

Integration role:
- Used by higher DVB cores for buffering protocol fragments or packet queues; in this subset, `dvb_ca_en50221.c` uses packetized mode for CAM message reassembly.

Risks:
- Concurrency model is subtle: correctness relies on pointer update ordering, not full locking around all operations.
- `pkt_write()` rolls back only `pwrite` on failure after header emission attempt; callers should understand partial-write expectations.
- Packet iteration/disposal assumes well-formed headers already present in the ring.

Study notes:
- The comments explain the intended memory-ordering pairs; they are part of the implementation contract.
- `pkt_dispose()` only compacts disposed packets from the head, so out-of-order disposal leaves holes until earlier packets are disposed.
