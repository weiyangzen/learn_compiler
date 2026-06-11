# Research: sources/bpf-next/fs/smb/client/cifs_spnego.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_spnego.c`
- Purpose: CIFS SPNEGO upcall key management, including request-key description construction and a dedicated key type/keyring.
- Important symbols/configuration: `cifs_spnego_key_type` defines instantiate/destroy/describe behavior; `cifs_get_spnego_key()` builds a description string including protocol version, host, IP, security mech, uid/creduid, optional username, pid, and upcall target before calling `request_key()` under `spnego_cred`; `init_cifs_spnego()` creates a private thread keyring and registers the key type.
- Dependencies: Linux keyring subsystem, CIFS session/server state, security mechanism flags populated by negotiation, and CIFS debug/trace helpers.
- Integration role: supplies the auth material fetch path used when CIFS relies on userspace helpers for Kerberos/SPNEGO session setup.
- Risks: description-string format is effectively an ABI with userspace request-key helpers; auth mechanism fallback silently chooses `krb5` if the server auth type is unknown/missing; lifetime of `spnego_cred` and its keyring is global to the module.
- Study notes: the custom key payload is raw preparsed bytes copied into `key->payload.data[0]`; debug builds may dump returned blobs.
