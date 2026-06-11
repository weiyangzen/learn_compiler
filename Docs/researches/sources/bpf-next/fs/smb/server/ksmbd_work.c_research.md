# Research: sources/bpf-next/fs/smb/server/ksmbd_work.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/ksmbd_work.c`
- Purpose: allocation, cleanup, queueing, and response-iovec assembly for per-request `ksmbd_work` objects.
- Important symbols: `ksmbd_alloc_work_struct()`, `ksmbd_free_work_struct()`, pool/workqueue init/destroy, `ksmbd_queue_work()`, `ksmbd_iov_pin_rsp*()`, `allocate_interim_rsp_buf()`.
- Dependencies: kernel slab/workqueue APIs, connection IDA for async IDs, RFC1001 length helper from shared SMB code.
- Integration role: wraps one pending SMB request, including request/response buffers, compound state, async cancellation metadata, and outbound `kvec` layout.
- Risks: iovec growth is manual and stateful (`iov_idx`, `iov_cnt`, `iov_alloc_cnt`); mistakes here would corrupt response framing. `ksmbd_free_work_struct()` assumes ownership of several optional buffers and auxiliary reads, so double-ownership elsewhere would be unsafe.
- Study notes: first response iov slot is reserved for the 4-byte RFC1002 length field and is initialized lazily when pinning the first payload buffer.
