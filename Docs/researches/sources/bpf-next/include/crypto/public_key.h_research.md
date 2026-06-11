# Research: sources/bpf-next/include/crypto/public_key.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/public_key.h`
Kernel asymmetric public-key object model. `public_key` stores key material plus OIDs/flags, `public_key_signature` stores verifier inputs, and the header exposes free helpers, keyring restriction hooks, query/verify APIs, and config-gated verification stubs. Integration role is common trust/signature infrastructure; risks are policy-sensitive restriction helpers and config-dependent no-op fallbacks.
