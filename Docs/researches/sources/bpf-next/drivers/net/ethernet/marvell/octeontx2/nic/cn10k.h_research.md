# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.h`
- Purpose: public CN10K NIC header exposing hardware-op prototypes and a small scheduler helper.
- Important symbols: `mtu_to_dwrr_weight()` converts MTU to scheduler quantum using `pfvf->hw.dwrr_mtu`; prototypes cover LMTST init, SQ AQ init, pool refill, policer allocation/config, and hardware-op selection.
- Dependencies: `otx2_common.h` for `struct otx2_nic`, queue types, and capability bits.
- Integration role: lightweight interface layer between generic NIC code and CN10K/CN20K implementations.
- Risks: `mtu_to_dwrr_weight()` assumes `hw.dwrr_mtu` is nonzero; callers rely on earlier AF setup to guarantee that.
- Study notes: CN20K reuses multiple CN10K implementations (`cn10k_sqe_flush`, refill path, policer helpers), so this header effectively serves both generations.
