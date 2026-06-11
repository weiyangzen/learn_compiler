# Research: sources/bpf-next/include/net/tls_toe.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tls_toe.h`

- Purpose: interface for registered inline TLS TOE devices handling listen-socket hashing/unhashing and device lifecycle.
- Important symbols/configuration: `struct tls_toe_device` with `feature`, `hash`, `unhash`, `release`, `kref`; helpers `tls_toe_{bypass,hash,unhash,register_device,unregister_device}`.
- Dependencies: generic `struct sock`, `kref`, linked-list registration.
- Integration role: abstracts optional TOE provider hooks from the rest of TLS networking code.
- Risks/study notes: API is pointer-heavy and optional by design; driver lifetime is reference-counted, so release semantics are external and critical.
