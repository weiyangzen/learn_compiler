# Research: sources/bpf-next/net/rxrpc/security.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/security.c`
- Purpose: security glue/registry. It declares the compile-time `rxrpc_security_types[]` table, fans out init/exit across registered security modules, selects client call/connection security from key tokens, validates incoming packet `securityIndex`, and looks up server-side security keys in a bound service keyring.
- Integration/risk/study: this is the bridge between generic RxRPC flow and concrete security implementations (`rxrpc_no_security`, `rxkad`, `rxgk_yfs`). The key-description strings built in `rxrpc_look_up_server_security()` (`service:secidx[:kvno[:enctype]]`) are an implicit ABI with key creation code, so mismatches here will surface as authentication failures rather than compile-time errors.
