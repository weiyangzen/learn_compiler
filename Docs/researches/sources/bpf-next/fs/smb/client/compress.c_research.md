# Research: sources/bpf-next/fs/smb/client/compress.c

Source group: `group-003659-6b439a67acc3`
Grouped report: `Docs/researches/groups/group-003659-6b439a67acc3_research.md`

## `sources/bpf-next/fs/smb/client/compress.c`
- Purpose: SMB 3.1.1 I/O compression policy and send path. It decides whether a read/write should use compression and, for writes, compresses payloads with LZ77 before handing the request to the transport send callback.
- Important symbols/configuration:
  - `should_compress()`: policy gate. Requires negotiated server compression, `SMB2_SHAREFLAG_COMPRESS_DATA`, and only permits SMB2 read responses or sufficiently large writes (`>= SMB_COMPRESS_MIN_LEN`).
  - `is_compressible()`: heuristic classifier over sampled uncompressed data.
  - Heuristics: `collect_sample()`, `has_repeated_data()`, `is_mostly_ascii()`, `calc_byte_distribution()`, `has_low_entropy()`.
  - `smb_compress()`: materializes iterator data into a linear buffer, compresses with `lz77_compress()`, wraps it with `smb2_compression_hdr`, and falls back to uncompressed send if compression is ineffective.
- Dependencies:
  - SMB2 wire types from `../common/smb2pdu.h`, server/session state from `cifsglob.h`, request plumbing via `struct smb_rqst` and `iov_iter`.
  - Compression backend from `compress/lz77.h`.
  - Kernel helpers: `sort()`, `copy_from_iter*()`, `kvzalloc()`.
- Integration role:
  - Sits in the SMB2/SMB3 send path as an optional transform layer after request assembly and before actual transmission.
  - Uses share/server negotiation state rather than per-call overrides, so it reflects connection capabilities negotiated elsewhere.
- Risks:
  - Only supports compression for writes with a very specific request layout (`rq_iov[0].iov_len == sizeof(struct smb2_write_req)`), so callers must preserve that invariant.
  - Heuristics are intentionally conservative; false negatives are preferable to wasted CPU, but that can reduce compression coverage.
  - Write compression copies the full payload into a temporary linear buffer, which adds memory and CPU overhead on large I/O.
- Study notes:
  - The main architectural split is “policy” (`should_compress`) vs “mechanism” (`smb_compress`).
  - The heuristic path is optimized to reject incompressible data quickly before paying LZ77 cost.
