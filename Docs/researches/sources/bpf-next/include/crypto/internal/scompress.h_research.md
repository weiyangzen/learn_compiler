# Research: sources/bpf-next/include/crypto/internal/scompress.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/scompress.h`
Internal synchronous compression counterpart to `acompress`. `scomp_alg` adds direct `compress/decompress` callbacks with a shared `crypto_acomp_streams` facility, and helpers expose tfm/algorithm access plus bulk registration. Integration role is offering a sync front-end for compressors that may also support async wrappers; main risks are per-CPU stream context handling and buffer length update contracts.
