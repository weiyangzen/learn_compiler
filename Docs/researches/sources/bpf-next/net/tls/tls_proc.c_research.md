# Research: sources/bpf-next/net/tls/tls_proc.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/tls_proc.c`
- Purpose: exports per-network-namespace TLS SNMP-like counters through `/proc/net/tls_stat`.
- Important symbols/config: `tls_mib_list[]` enumerates TLS current/offload/rekey/decrypt counters; code is compiled only with `CONFIG_PROC_FS`.
- Dependencies: uses `net->mib.tls_statistics`, `snmp_get_cpu_field_batch_cnt()`, and is initialized from `tls_main.c` via `tls_proc_init()`/`tls_proc_fini()`.
- Integration role: read-only observability surface for the counters incremented across TLS SW/HW paths.
- Risks: minimal logic, but proc creation failure aborts TLS per-net setup.
- Study notes: useful as a compact map of which runtime events the TLS subsystem considers important enough to count.
