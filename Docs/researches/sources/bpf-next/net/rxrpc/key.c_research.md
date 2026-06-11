# Research: sources/bpf-next/net/rxrpc/key.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/key.c`
Defines the `rxrpc` key type and all visible token parsing/serialization logic. Important symbols are `key_type_rxrpc`, the XDR parsers `rxrpc_preparse_xdr_rxkad()` / `rxrpc_preparse_xdr_yfs_rxgk()`, legacy v1 parsing in `rxrpc_preparse()`, token cleanup, `rxrpc_request_key()`, `rxrpc_get_server_data_key()`, `rxrpc_get_null_key()`, and `rxrpc_read()` for XDR export. Integration spans Linux keyrings, security module selection, and server-side session-key material; study risks are obvious because this is security-sensitive parser code, and a concrete code-level issue is that `rxrpc_get_server_data_key()` accepts `kvno` but writes `data.v1.kvno = 0`, ignoring the argument.
