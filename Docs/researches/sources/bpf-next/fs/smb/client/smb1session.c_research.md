# Research: sources/bpf-next/fs/smb/client/smb1session.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1session.c`
- Purpose: SMB1 session-setup state machine for NTLMv2, Kerberos/SPNEGO, and raw NTLMSSP authentication.
- Important symbols: `struct sess_data`, `cifs_ssetup_hdr`, string encoders/decoders (`unicode_ssetup_strings`, `ascii_ssetup_strings`, `decode_unicode_ssetup`, `decode_ascii_ssetup`), buffer lifecycle helpers (`sess_alloc_buffer`, `sess_free_buffer`, `sess_sendreceive`, `sess_establish_session`), auth flows (`sess_auth_ntlmv2`, `sess_auth_kerberos`, `sess_auth_rawntlmssp_negotiate`, `sess_auth_rawntlmssp_authenticate`), dispatcher `CIFS_SessSetup`.
- Dependencies: SMB1 session setup PDUs, generic NTLMSSP builders from `sess.c`, SPNEGO upcall interface, Unicode helpers, transport `SendReceive2`, session key/signing state on `TCP_Server_Info`.
- Integration role: executes the SMB1 login exchange, assembles iovec-based requests, parses returned UID/server strings, and establishes signing/session-key state.
- Risks: sensitive-memory handling is explicit and important here; multi-phase raw NTLMSSP flow depends on state carried in `ses->ntlmssp` and `ses->auth_key`; response parsing is offset/length-heavy and protocol-version-sensitive.
- Study notes: the design is iterative through `sess_data->func`; each auth mechanism is a self-contained mini state machine sharing common buffer and header helpers.
