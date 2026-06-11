# Research: sources/bpf-next/fs/lockd/clntxdr.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/clntxdr.c`
- Purpose: client-side XDR encoder/decoder for NLM versions 1 and 3, plus registration of supported client-side program versions.
- Important symbols: `NLM_*_sz` size macros; 32-bit offset helpers `loff_t_to_s32()` / `nlm_compute_offsets()`; primitive encoders/decoders mirroring `clnt4xdr.c`; `nlm_xdr_enc_*` / `nlm_xdr_dec_*`; procedure table `nlm_procedures[]`; `nlm_program` with versions 1, 3, and optionally 4.
- Dependencies/configuration: always provides v1/v3, conditionally references `nlm_version4` under `CONFIG_LOCKD_V4`; uses NFSv2 file-handle size for older protocols.
- Integration role: defines the SunRPC `rpc_program` used by `host.c` when constructing peer RPC clients; this is the root protocol table for lockd client traffic.
- Risks: older protocols truncate or clamp offsets to 32-bit semantics; decode paths must accept some nonstandard server behavior such as empty HPUX cookies.
- Study notes: this file is the protocol-version switchboard; compare its `nlm_program` with `nlm.h` proc numbers and `clnt4xdr.c`’s version object.
