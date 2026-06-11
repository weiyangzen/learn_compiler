# Research: sources/bpf-next/fs/smb/client/asn1.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/asn1.c`
- Purpose: minimal ASN.1/SPNEGO decode glue for CIFS session setup.
- Important symbols/configuration: `decode_negTokenInit()` runs the generated BER decoder against `cifs_spnego_negtokeninit_decoder`; `cifs_gssapi_this_mech()` verifies outer SPNEGO OID; `cifs_neg_token_init_mech_type()` sets capability booleans on `TCP_Server_Info` for Kerberos, MS Kerberos, NTLMSSP, IAKerb, and U2U.
- Dependencies: generated ASN.1 decoder header, OID registry lookup helpers, CIFS debug logging, and `TCP_Server_Info` security fields.
- Integration role: parses server-provided security negotiation blobs and records which auth mechanisms the server advertises.
- Risks: unknown mech OIDs are logged and ignored rather than failing, except for an unexpected outer SPNEGO OID; success is returned as `1/0` rather than errno-style, so call sites must treat it as a boolean decoder result.
- Study notes: this file is intentionally thin because the ASN.1 grammar-generated decoder does the structural parsing.
