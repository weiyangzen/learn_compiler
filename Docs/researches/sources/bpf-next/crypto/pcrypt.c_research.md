# Research: sources/bpf-next/crypto/pcrypt.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/pcrypt.c`
Purpose: parallel AEAD wrapper that dispatches child crypto work through padata. Important symbols: `pcrypt_aead_{encrypt,decrypt}` build child requests and submit via `padata_do_parallel()`, `pcrypt_aead_done()` serializes completion, and per-instance `psenc`/`psdec` shells target global `pencrypt`/`pdecrypt` padata instances. Dependencies: AEAD template API, `crypto/pcrypt.h`, padata, kobject/kset sysfs plumbing, and CPU topology. Integration role: adds an async “parallelize this AEAD” layer with raised priority and preserved public algorithm name. Risks/study notes: fallback to direct child execution on `-EBUSY` changes performance mode at runtime; module-global padata instances make init/teardown ordering important.
