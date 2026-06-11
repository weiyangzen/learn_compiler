# Research: sources/bpf-next/fs/lockd/xdr.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/xdr.c`
- Purpose: manual XDR decode/encode implementation for classic NLM arguments and replies used by both lockd server and client paths.
- Important symbols/config: `svcxdr_decode_fhandle()` constrains file handles to exactly `NFS2_FHSIZE`; `svcxdr_decode_lock()` parses caller/fh/owner/svid/range into `struct nlm_lock`; public decoders include `nlmsvc_decode_*`, and encoders include `nlmsvc_encode_testres`, `nlmsvc_encode_res`, `nlmsvc_encode_shareres`. Range conversion helpers `s32_to_loff_t()` / `loff_t_to_s32()` clamp to `NLM_OFFSET_MAX`.
- Dependencies/integration: uses helper primitives from `svcxdr.h` and type declarations in `xdr.h`. Consumed by `svcproc.c` procedure tables.
- Risks: several protocol constraints are narrower than spec, notably file-handle length and cookie length; `nlmsvc_decode_shareargs()` even comments that original range checks are missing; legacy 32-bit range encoding means large offsets are saturated on encode.
- Study notes: lock decoding initializes `file_lock` as read lock by default and later callers flip to write/unlock based on higher-level booleans. `nlmsvc_encode_testrply()` conditionally appends holder info only for `nlm_lck_denied`.
