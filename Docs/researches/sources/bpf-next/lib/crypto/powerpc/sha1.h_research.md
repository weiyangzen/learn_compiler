# Research: sources/bpf-next/lib/crypto/powerpc/sha1.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/sha1.h`
Selects between SPE and scalar SHA-1 backends, defining `spe_begin()/spe_end()` and limiting preempt-disabled work via `MAX_BYTES` when `CONFIG_SPE` is set. Integration is conventional but context-sensitive; the main study note is how the header bounds latency while still batching blocks efficiently.
