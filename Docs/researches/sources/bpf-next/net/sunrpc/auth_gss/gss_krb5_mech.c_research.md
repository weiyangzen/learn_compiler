# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_mech.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_mech.c`
- Purpose: Kerberos GSS mechanism registration and context import; defines supported pseudoflavors/enctypes and allocates per-context crypto state.
- Important symbols/config:
  - `supported_gss_krb5_enctypes[]`: compile-time enabled enctype table with crypto names and function pointers.
  - `gss_kerberos_pfs[]`: pseudoflavors `krb5`, `krb5i`, `krb5p`.
  - `gss_krb5_prepare_enctype_priority_list()`: builds the `enctypes=` string exported to user-space upcalls.
  - `gss_krb5_import_sec_context()`: imports user-space context blobs into `struct krb5_ctx`.
- Dependencies: generic GSS mechanism switch, internal enctype/key helpers, crypto allocation APIs, auth_gss parser helpers.
- Integration role:
  - Registers the mechanism with `gss_mech_register()`.
  - Supplies the GSS API ops used by generic RPCSEC_GSS code (`get_mic`, `verify_mic`, `wrap`, `unwrap`, `delete_sec_context`).
  - Turns imported raw session state into live cipher/hash handles.
- Risks:
  - Context import trusts a binary blob layout from user space; malformed lengths or unsupported enctypes fail import.
  - `gss_krb5_import_ctx_v2()` has a long partial-allocation unwind path.
  - Enctype availability depends on kernel config and crypto algorithm availability.
- Study notes: this is the bridge between abstract GSS mech registration and concrete Kerberos crypto behavior.
