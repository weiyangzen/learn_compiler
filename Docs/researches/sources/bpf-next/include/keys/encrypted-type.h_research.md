# Research: sources/bpf-next/include/keys/encrypted-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/encrypted-type.h`
Payload definition and type declaration for encrypted keys. `struct encrypted_key_payload` stores format/master-description strings, IV, encrypted/decrypted buffers, several lengths, an RCU head, and trailing payload data, while `key_type_encrypted` identifies the key type. Risk/study note: many pointers reference slices of one allocated blob, so lifetime/layout discipline is central to safe use.
