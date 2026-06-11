# Research: sources/bpf-next/include/keys/big_key-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/big_key-type.h`
Public declarations for the “big_key” key type. It exports `key_type_big_key` plus preparse/free/revoke/destroy/describe/read/update hooks, showing that implementation is elsewhere but this header is the internal interface for the key subsystem. Study note: the design splits lifecycle operations cleanly, which is useful when tracing key-type registration.
