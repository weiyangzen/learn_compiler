# Research: sources/bpf-next/drivers/crypto/nx/nx-common-pseries.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-common-pseries.c`
Purpose: pSeries backend for NX 842 compression via hypervisor `vio_h_cop_sync`, with OF-driven capability updates and sysfs counters. Important symbols: `struct nx842_devdata`, `check_constraints()`, scatterlist builders for pHyp, `nx842_pseries_compress()/decompress()`, OF parsing/update pipeline `nx842_OF_*`, OF notifier, counter/sysfs helpers, and `nx842_probe()/remove()`. Dependencies/integration: wraps the shared `nx842_crypto_*` API into a `scomp_alg`, depends on VIO, VAS userspace API registration, OF properties `status`, `ibm,max-sg-len`, `ibm,max-sync-cop`, and hypervisor capability query `h_query_vas_capabilities()`. Risks/study notes: driver state is RCU-managed and hot-updated from OF reconfiguration; enabling/disabling hardware at runtime is property-driven; `nx842_OF_upd()` uses `strncmp(..., new_prop->length)` checks that deserve careful review because the logic for “recognized property” is easy to get wrong.
