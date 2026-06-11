# Research: sources/bpf-next/fs/smb/client/smb1transport.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb1transport.c`
Implements SMB1 request/response transport helpers around MID lifecycle, signing, receive validation, and legacy `TRANSACTION2` multi-response reassembly.

Important symbols and flow:
- `alloc_mid()`, `allocate_mid()`, `cifs_setup_request()`, `cifs_setup_async_request()`: allocate and queue `mid_q_entry`, attach callback/creator metadata, and sign requests via `cifs_sign_rqst()`.
- `SendReceive()`, `SendReceive2()`, `SendReceiveNoRsp()`: thin wrappers that package `kvec`/`smb_rqst` and call `cifs_send_recv()`, with response-buffer ownership handled by `free_rsp_buf()`.
- `cifs_check_receive()`: dumps the SMB, verifies SMB1 signatures when enabled, may force reconnect if verification fails and signing is not mandatory, then maps SMB status via `map_and_check_smb_error()`.
- `check2ndT2()`, `coalesce_t2()`, `cifs_check_trans2()`: detect fragmented `SMB_COM_TRANSACTION2` replies and merge secondary data into the first response while updating `DataCount`, BCC, and PDU length.
- `check_smb_hdr()` and `checkSMB()`: protocol/response sanity checking, RFC1001 length verification, special handling for malformed short error replies and known server quirks.

Dependencies:
- Core CIFS state types from `cifsglob.h`, request/signing helpers from `cifsproto.h`, SMB1/2 protocol headers, mempool/list/spinlock/task APIs, and server reconnect/error mapping helpers.
- Uses global transport state such as `cifs_mid_pool`, `mid_count`, `CIFSMaxBufSize`, and queue locks on `TCP_Server_Info`.

Integration role:
- This is the SMB1 wire-transport validation path used before upper-layer SMB1 operations consume replies. It bridges session state, request signing, MID tracking, and server error translation.

Risks:
- Heavy reliance on manual length arithmetic and in-place buffer mutation in `coalesce_t2()` makes boundary mistakes security-sensitive.
- Some malformed-response paths deliberately tolerate buggy servers; interoperability exceptions can hide protocol inconsistencies.
- `checkSMB()` mixes protocol validation with compatibility workarounds, so behavior changes risk regressions against old servers.

Study notes:
- Follow the lifecycle `allocate_mid` -> `cifs_send_recv` -> `cifs_check_receive` -> `dequeue/release_mid`.
- `TRANSACTION2` handling is SMB1-specific technical debt; compare with SMB2 validation in `smb2misc.c` for modernization differences.
