# Research: sources/bpf-next/fs/lockd/clnt4xdr.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/clnt4xdr.c`
- Purpose: client-side XDR encoder/decoder for NLM version 4 RPC messages.
- Important symbols: size macros such as `NLM4_lockargs_sz`; offset helpers `loff_t_to_s64()` and `nlm4_compute_offsets()`; primitive encoders/decoders for booleans, cookies, netobjs, status, holders, and locks; `nlm4_xdr_enc_*` / `nlm4_xdr_dec_*`; `nlm4_procedures[]`; exported `nlm_version4`.
- Dependencies/configuration: compiled when `CONFIG_LOCKD_V4` is enabled; uses `struct nlm_args`, `struct nlm_res`, `lockd_set_file_lock_range4()`, SunRPC XDR stream APIs, and NFSv3 file-handle sizing.
- Integration role: supplies the client RPC procedure table used by `host.c`/`clntproc.c` when talking to NLMv4 peers.
- Risks: protocol encoding is byte-precise and bounded by compile-time size checks; status values are intentionally handled in network byte order; lock-range conversion clamps to NLMv4 protocol limits and uses zero length for EOF.
- Study notes: compare with `clntxdr.c` to see the exact v3/v4 wire differences, especially 32-bit vs 64-bit offsets and expanded status enum.
