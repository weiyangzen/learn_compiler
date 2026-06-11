# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/Makefile

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/Makefile`
- Purpose: build wiring for OcteonTX CPT PF and VF drivers.
- Important symbols: `obj-$(CONFIG_CRYPTO_DEV_OCTEONTX_CPT)`, `octeontx-cpt-objs`, `octeontx-cptvf-objs`.
- Dependencies: Kconfig symbol `CONFIG_CRYPTO_DEV_OCTEONTX_CPT`; object lists show PF code split into main/mailbox/ucode and VF code split into main/mailbox/request-manager/algorithms.
- Integration role: produces two modules, one PF-facing and one VF-facing, from a shared directory.
- Risks: object composition shows VF crypto algorithm registration lives in VF code, so build or link issues there affect actual crypto API exposure.
