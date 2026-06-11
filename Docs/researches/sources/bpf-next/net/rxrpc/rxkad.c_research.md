# Research: sources/bpf-next/net/rxrpc/rxkad.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxkad.c`
- Purpose: implements classic RxKAD security. It prepares server DES keys, initializes per-connection `pcbc(fcrypt)` state, allocates/alines tx buffers, secures/verifies packets in PLAIN/AUTH/ENCRYPT modes, issues/responds to RxKAD challenges, and verifies server responses by decrypting tickets plus response bodies.
- Integration/risk/study: depends on legacy skcipher APIs, `key_type_rxrpc`, and server-key lookup from `security.c`. This is one of the most brittle areas: checksum chaining, 8-byte padding, manual ticket parsing, and the global pinned cipher (`rxkad_ci`/`rxkad_ci_req`) all deserve careful attention when studying correctness or side effects.
