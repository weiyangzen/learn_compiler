# Research: sources/bpf-next/net/rxrpc/server_key.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/server_key.c`
- Purpose: RxRPC server-side key management, defining the `rxrpc_s` key type and helpers to attach server security keyrings and response-management policy to sockets.
- Important symbols: `key_type_rxrpc_s`; description validator `rxrpc_vet_description_s()` for `"<serviceId>:<securityIndex>[:...]"`; `rxrpc_preparse_s()` dispatches to security-class-specific server-key parsing; `rxrpc_server_keyring()` resolves a userspace-provided keyring description; `rxrpc_sock_set_security_keyring()` and `rxrpc_sock_set_manage_response()` are exported kernel helpers.
- Dependencies/configuration: uses the Linux keyring subsystem (`request_key`, `generic_key_instantiate`), `rxrpc_security_lookup()`, and optional security-class hooks such as `preparse_server_key`, `free_preparse_server_key`, `destroy_server_key`, and `describe_server_key`.
- Integration role: provides the indirection layer between generic RxRPC sockets and concrete security-class key material, including userspace-assisted challenge/response handling via `RXRPC_SOCK_MANAGE_RESPONSE`.
- Risks: description parsing is intentionally strict; security keyring can only be set once; kernel helper additionally requires `RXRPC_UNBOUND` state; behavior differs by security class because some classes may ignore manage-response.
- Study notes: this file is mostly dispatch glue; the real key semantics live behind `struct rxrpc_security` hooks.
