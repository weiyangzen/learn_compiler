# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/Makefile

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/Makefile`
- Purpose: build wiring for the NIC-side Marvell RVU drivers.
- Important symbols/configuration: `CONFIG_OCTEONTX2_PF` builds `rvu_nicpf.o` + `otx2_ptp.o`; `CONFIG_OCTEONTX2_VF` builds `rvu_nicvf.o` + `otx2_ptp.o`; `CONFIG_RVU_ESWITCH` adds `rvu_rep.o`. Optional objects are gated by `CONFIG_DCB`, `CONFIG_MACSEC`, and `CONFIG_XFRM_OFFLOAD`.
- Dependencies: adds `ccflags-y += -I$(srctree)/drivers/net/ethernet/marvell/octeontx2/af`, so NIC code directly includes AF headers.
- Integration role: shows that representor support on the NIC side (`rvu_rep.o`, built from `rep.o`) is feature-gated separately from AF logic, while MACsec/IPsec are optional CN10K add-ons.
- Risks: AF include-path coupling means NIC and AF headers must stay in sync; this is practical but tight.
- Study notes: `cn10k.c`, `cn20k.c`, `cn10k_macsec.c`, and `cn10k_ipsec.c` are PF-only features in this build graph.
