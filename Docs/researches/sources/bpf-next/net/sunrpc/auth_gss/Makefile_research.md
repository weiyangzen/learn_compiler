# Research: sources/bpf-next/net/sunrpc/auth_gss/Makefile

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/Makefile`
- Purpose: kbuild wiring for RPCSEC_GSS client/server support, Kerberos mechanism code, and KUnit tests.
- Important symbols/config:
  - `CONFIG_SUNRPC_GSS` builds `auth_rpcgss.o` from `auth_gss.o`, mechanism switch, svc auth, upcall, XDR, trace.
  - `CONFIG_RPCSEC_GSS_KRB5` builds `rpcsec_gss_krb5.o` from Kerberos mech/crypto/wrap pieces.
  - `CONFIG_RPCSEC_GSS_KRB5_KUNIT_TEST` builds `gss_krb5_test.o`.
- Dependencies: kernel config gates feature presence; object grouping shows layering between generic GSS and Kerberos-specific implementation.
- Integration role: determines which auth flavors and test coverage exist in the built kernel.
- Risks: feature availability is compile-time fragmented; many runtime paths in `auth_gss.c` assume the corresponding mechanism module is loadable.
- Study notes: this file is the map of subsystem boundaries: generic RPCSEC_GSS vs Kerberos mechanism vs tests.
