# Research: sources/bpf-next/fs/smb/client/compress.h

Source group: `group-003659-6b439a67acc3`
Grouped report: `Docs/researches/groups/group-003659-6b439a67acc3_research.md`

## `sources/bpf-next/fs/smb/client/compress.h`
- Purpose: public interface and build-time gating for SMB compression support.
- Important symbols/configuration:
  - `SMB_COMPRESS_HDR_LEN`, `SMB_COMPRESS_PAYLOAD_HDR_LEN`, `SMB_COMPRESS_MIN_LEN`: protocol/layout constants used by the compression send path.
  - `compress_send_fn`: callback type used by `smb_compress()` to hand off either compressed or original requests.
  - `smb_compress_alg_valid()`: validates negotiated/received algorithm IDs; supports `LZ77` and `PATTERN`, treats `NONE` as conditionally valid only when explicitly allowed.
  - Entire feature is gated by `CONFIG_CIFS_COMPRESSION`; disabled builds stub out APIs with `-EOPNOTSUPP`/`false`.
- Dependencies:
  - Depends on SMB2 PDU definitions and CIFS core types.
- Integration role:
  - Small façade separating generic client code from optional compression implementation.
  - Encodes negotiation-time algorithm validation policy in one inline helper.
- Risks:
  - The stubs change semantics by type-erasing parameters to `void *`; callers must rely on compile-time linkage rather than type safety in disabled builds.
  - Header says `PATTERN` is valid, but this subset only shows LZ77 send implementation, so support is broader in negotiation than in visible compression code.
- Study notes:
  - This file is mostly ABI/config glue; the meaningful behavior is the `CONFIG_CIFS_COMPRESSION` split and the algorithm whitelist.
