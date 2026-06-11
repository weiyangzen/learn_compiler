# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_wrap.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_wrap.c`
- Purpose: Kerberos v2 wrap/unwrap token framing around encrypted RPC payloads, including RRC rotation handling and XDR buffer reshaping.
- Important symbols/config:
  - Rotation helpers `rotate_buf_a_little()`, `_rotate_left()`, `rotate_left()` implement RFC RRC handling over XDR buffers.
  - `gss_krb5_wrap_v2()`: prepends wrap token header, sets flags/sequence, delegates payload encryption.
  - `gss_krb5_unwrap_v2()`: validates token header, rotates ciphertext if needed, decrypts, checks embedded header, trims confounder/checksum/EC.
- Dependencies: `xdr_extend_head`, `xdr_buf_trim`, read/write XDR helpers, enctype `encrypt`/`decrypt` hooks.
- Integration role: referenced by every supported enctype’s `wrap`/`unwrap` pointer and called via the generic GSS mechanism switch.
- Risks:
  - In-place XDR movement is delicate; head/tail lengths and `len` must stay coherent.
  - `RRC` rotation and header revalidation are protocol-critical; mistakes cause silent interoperability failures.
  - Unwrap returns generic `GSS_S_FAILURE` for many causes, which can obscure diagnosis.
- Study notes: the decrypted “inner” header check is the main integrity guard tying ciphertext back to the outer token metadata.
