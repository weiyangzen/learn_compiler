# Research: sources/bpf-next/crypto/proc.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/proc.c`
Purpose: `/proc/crypto` seq_file implementation for enumerating registered crypto algorithms. Important symbols: `c_start/c_next/c_stop` walk `crypto_alg_list` under `crypto_alg_sem`, and `c_show()` prints common metadata plus type-specific details or `cra_type->show()`. Dependencies: internal crypto registry globals from `internal.h`, procfs, seq_file, and FIPS status. Integration role: user-visible introspection surface for the crypto subsystem. Risks/study notes: output depends on optional type hooks; unknown types fall back to minimal reporting.
