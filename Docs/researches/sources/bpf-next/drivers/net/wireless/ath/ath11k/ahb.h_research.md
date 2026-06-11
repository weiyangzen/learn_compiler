# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.h`
- Purpose: Small private header for AHB-specific per-device state and suspend/recovery constants.
- Important symbols/config: `ATH11K_AHB_RECOVERY_TIMEOUT`; SMP2P bitfield masks `ATH11K_AHB_SMP2P_SMEM_*`; `enum ath11k_ahb_smp2p_msg_id` with power-save enter/exit values; `struct ath11k_ahb` stores `rproc`, firmware/IOMMU mapping state, and SMEM state handle/sequence number.
- Dependencies: Extends `struct ath11k_base` through `drv_priv`; requires remoteproc, IOMMU, and Qualcomm SMEM state types.
- Integration role: Backing storage for `ath11k_ahb_priv(ab)` used throughout `ahb.c` for firmware-memory setup, remoteproc boot/shutdown, and WoW suspend/resume signaling.
- Risks: The `seq_no` is only `unsigned short`; wrap is probably acceptable but not handled explicitly here. The private struct is bus-specific, so misuse from non-AHB paths would be invalid.
- Study notes: Read alongside `ath11k_core_alloc()` and `ath11k_ahb_probe()` to see how `drv_priv` is sized and populated.
