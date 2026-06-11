# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_vf_regs.h

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_vf_regs.h`
- Purpose: VF-side register map for reset state, admin queue mailbox, queue doorbells, interrupt control, and RSS key/LUT programming.
- Important symbols: `VFGEN_RSTAT`, `VF_ATQ*`/`VF_ARQ*`, `VF_QTX_TAIL*`, `VF_QRX*`, `VF_INT_DYN_CTL*`, `VF_INT_ITRN*` variants for different vector capacities, and `VF_QF_HENA/HKEY/HLUT`.
- Dependencies/integration: selected by VF device ops and register-init code; gives the low-level offsets used by mailbox, interrupt, and RSS paths when the device is operating as a VF.
- Risks/study notes: multiple `VF_INT_ITRN*` layouts indicate hardware variants with different vector table spacing; callers must choose the correct form from negotiated/device-specific capabilities.
