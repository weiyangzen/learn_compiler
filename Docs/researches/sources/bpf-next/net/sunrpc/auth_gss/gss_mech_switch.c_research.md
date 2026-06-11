# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_mech_switch.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_mech_switch.c`
- Purpose: registry and dispatch layer for pluggable GSS mechanisms and pseudoflavors.
- Important symbols/config:
  - `registered_mechs` RCU list plus `registered_mechs_lock`.
  - `gss_mech_register()/unregister()`: lifecycle for mechanism modules.
  - Lookup helpers by name, OID, and pseudoflavor.
  - Conversion helpers `gss_mech_info2flavor()`, `gss_mech_flavor2info()`, `gss_pseudoflavor_to_service()`, `gss_pseudoflavor_to_datatouch()`.
  - `gss_import_sec_context()`, `gss_get_mic()`, `gss_wrap()`, `gss_delete_sec_context()`: generic wrappers over mechanism ops.
- Dependencies: module auto-loading, OID formatting, svc auth-domain registration, GSS API structs, tracepoints.
- Integration role: central abstraction layer between generic RPCSEC_GSS code and individual mechanisms like Kerberos.
- Risks:
  - Module lifetime is refcount-managed through lookup helpers; callers must pair with `gss_mech_put()`.
  - Service-side pseudoflavor registration allocates auth-domain names and domains that must unwind cleanly on failure.
- Study notes: if tracing flavor/OID translation bugs, start here before digging into any concrete mechanism.
