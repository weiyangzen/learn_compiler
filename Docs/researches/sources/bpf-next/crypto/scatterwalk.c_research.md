# Research: sources/bpf-next/crypto/scatterwalk.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/scatterwalk.c`
Purpose: generic scatterlist traversal and copy helpers used widely by crypto code. Important symbols: `scatterwalk_skip()`, `memcpy_{from,to}_scatterwalk()`, `memcpy_{from,to}_sglist()`, `memcpy_sglist()`, and `scatterwalk_ffwd()` which builds a forward-skipped 2-entry sg view. Dependencies: scatterlist/page APIs, optional HIGHMEM handling, and dcache flush helpers. Integration role: foundational utility layer for request preprocessing and sg manipulation across the crypto subsystem. Risks/study notes: `memcpy_sglist()` only supports exact aliasing or no overlap; other overlap patterns are explicitly unsupported.
