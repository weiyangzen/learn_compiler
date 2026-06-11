# Research: sources/bpf-next/arch/powerpc/platforms/pseries/msi.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/msi.c`
- Purpose: pSeries MSI/MSI-X allocation layer using RTAS to allocate interrupt sources and Linux MSI parent domains to expose them.
- Important symbols/config: `rtas_change_msi()`, `rtas_prepare_msi_irqs()`, `msi_quota_for_device()`, `pseries_msi_ops_prepare/teardown()`, `pseries_irq_domain_alloc/free()`, `pseries_msi_allocate_domains()`, `rtas_msi_init()`.
- Dependencies: RTAS functions `ibm,query-interrupt-source-number` and `ibm,change-msi`, OF properties `ibm,req#msi`, `ibm,req#msi-x`, `ibm,pe-total-#msi`, PCI EEH topology, generic MSI-lib/irqdomain infrastructure.
- Integration role: computes per-PE quotas, asks firmware for MSI/MSI-X vectors, maps resulting HW IRQs into Linux domains, and disables stale firmware-assigned MSI during PCI fixup.
- Risks: RTAS allocation is all-or-nothing per device, quota math depends on OF topology and device requests, and there is a Gen2-specific 32-bit MSI address hack for older firmware behavior.
- Study notes: MSI-X requests may be rounded up to a power of two if quota permits; teardown disables all MSI on the device rather than individual vectors because firmware lacks per-vector disable.
