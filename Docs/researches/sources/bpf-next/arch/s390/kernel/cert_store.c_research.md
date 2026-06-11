# Research: sources/bpf-next/arch/s390/kernel/cert_store.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/cert_store.c`
- Implements DIAG 0x320 certificate-store support: queries installed subcodes and store metadata, fetches certificate entries, validates hashes/format, creates custom keys in a `cert_store` keyring, and exposes refresh/status through `/sys/firmware/cert_store`.
- Key pieces are the packed firmware blocks (`vcssb`, `vcb`, `vce`), `fill_cs_keyring()`, SHA-256 verification, EBCDIC name conversion, key-type registration, and retry-on-`-EAGAIN` refresh logic. Dependencies span DIAG accounting, SCLP feature flags, the s390 debug facility, keyrings, sysfs, and crypto; visible risks include subtle key lifetime/refcount handling around returned key pointers and the strict assumption that certificate indices are contiguous and 1-based.
