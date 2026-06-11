# Research: sources/bpf-next/kernel/liveupdate/luo_session.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/luo_session.c`
- Purpose/integration: session container implementation for LUO. Owns incoming/outgoing session registries, session file descriptors, per-session ioctl handling, and serialization/deserialization of session metadata.
- Key symbols/deps: `struct luo_session_header` and `luo_session_global`; creation/retrieval paths `luo_session_create()` / `luo_session_retrieve()`; anon-inode based session file via `luo_session_getfile()`; reboot-path serializer `luo_session_serialize()` and boot-path `luo_session_deserialize()`. Delegates per-session file work to `luo_file_*`.
- Risks/study notes: session lookup is linear by name; fine for small counts but explicitly noted as O(n^2) risk during deserialization. Release path diverges sharply for outgoing vs incoming sessions: outgoing unpreserves, incoming finishes.
