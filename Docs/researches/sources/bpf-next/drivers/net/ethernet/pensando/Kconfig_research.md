# Research: sources/bpf-next/drivers/net/ethernet/pensando/Kconfig

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/Kconfig`
Purpose: build-time configuration entry point for Pensando Ethernet drivers.

Important symbols/configuration: `NET_VENDOR_PENSANDO` gates the vendor subtree; `IONIC` is a tristate depending on `64BIT && PCI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `NET_DEVLINK`, `DIMLIB`, `PAGE_POOL`, and `AUXILIARY_BUS`.

Dependencies: Kconfig symbols for PCI, PTP, devlink, DIM, page_pool, and auxiliary bus support.

Integration role: controls whether the `pensando/ionic` driver is built and ensures required subsystems are pulled in.

Risks: the `64BIT` hard dependency excludes 32-bit builds entirely; optional PTP support changes object composition in the sub-Makefile.

Study notes: the help text points to `Documentation/networking/device_drivers/ethernet/pensando/ionic.rst`, but that file is not part of this prompt, so behavior must be inferred only from code here.
