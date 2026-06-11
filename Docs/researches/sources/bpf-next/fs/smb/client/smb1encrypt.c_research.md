# Research: sources/bpf-next/fs/smb/client/smb1encrypt.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1encrypt.c`
- Purpose: SMB1 request signing and response signature verification using MD5-based CIFS signing.
- Important symbols: `cifs_calc_signature`, `cifs_sign_rqst`, `cifs_verify_signature`.
- Dependencies: MD5 crypto API, `fips_enabled`, common signature calculator `__cifs_calc_signature`, SMB1 header signature layout, server sequence numbers and session key state.
- Integration role: SMB1 transport/auth path uses this to sign outbound requests and validate inbound responses when signing is negotiated.
- Risks: disabled under FIPS; sequence-number mutation is stateful and must stay synchronized with transport; special-case handling for session setup dummy signatures and oplock-release packets affects verification coverage.
- Study notes: the key detail is that SMB1 signs over the packet with the signature field temporarily containing the sequence number.
