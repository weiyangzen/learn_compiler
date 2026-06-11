# Research: sources/bpf-next/drivers/iommu/fsl_pamu.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/fsl_pamu.c`
Purpose: Freescale PAMU core driver that allocates global PAACE/SPAACT/OMT tables, programs PAMU registers, enables LIODNs from device tree, and installs an access-violation ISR. Important symbols: global `ppaact`/`spaact`, `probed`, `pamu_enable_liodn()`, `pamu_config_ppaace()`, `setup_omt()`, `setup_liodns()`, `create_csd()`, `fsl_pamu_probe()`, and `fsl_pamu_init()` with `arch_initcall()` for very early bring-up. Dependencies are heavy on OF/device-tree discovery, PowerPC/QorIQ register layouts, memory barriers, and `pamu_domain_init()` from the domain layer; integration-wise this file establishes the hardware state that later IOMMU domain attach code mutates per LIODN. Risks/study notes: it is a singleton design that assumes one PAMU DT node, uses hard-coded table sizes/window sizes, has erratum-specific behavior in both `create_csd()` and the ISR, and relies on many DT properties (`fsl,liodn`, stash IDs, cache hierarchy) being correct.
