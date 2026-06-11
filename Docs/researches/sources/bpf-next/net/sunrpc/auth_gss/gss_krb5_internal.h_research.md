# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_internal.h

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_internal.h`
- Purpose: internal Kerberos mechanism ABI: enctype descriptors, context structure, and internal function declarations.
- Important symbols/config:
  - `struct gss_krb5_enctype`: central profile table for each enctype, including crypto algorithm names, key sizes, and function pointers for derive/encrypt/MIC/wrap operations.
  - `struct krb5_ctx`: imported security context plus derived crypto transforms and sequencing state.
  - `BITS2OCTETS`, `KRB5_CTX_FLAG_*`, inline `krb5_derive_key()`.
- Dependencies: `gss_krb5.h` constants, XDR netobj, crypto types.
- Integration role: shared contract across mech registration, key derivation, wrap/unseal, and tests.
- Risks: many fields are protocol-size sensitive; wrong `Kc/Ke/Ki` lengths or function-table pairing breaks interoperability.
- Study notes: the file is the best index for understanding what a supported enctype must provide.
