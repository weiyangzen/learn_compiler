# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/Kconfig

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/Kconfig`
Purpose: Kconfig entry for the Broadcom next-generation RoCE HCA driver.

Important symbols/configuration: `config INFINIBAND_BNG_RE`; `tristate`; hard dependencies on `64BIT`, `INET`, `DCB`, and `BNGE`; module name documented as `bng_re`.

Dependencies: requires the Broadcom Ethernet stack/config symbol `BNGE` plus networking/DCB support.

Integration role: controls whether the driver builds in or as a module, and constrains it to supported platform/network prerequisites.

Risks: tight dependency on `BNGE` means this RDMA driver is auxiliary to the Ethernet driver and cannot stand alone.

Study notes: useful to read alongside `bng_dev.c`, which uses the auxiliary bus and `bnge_*` APIs, explaining why `BNGE` is a hard dependency.
