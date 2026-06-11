# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.h

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.h`
- Purpose: FCoE-specific data definitions for ixgbe, centered on direct data placement (DDP) buffers and per-adapter/per-CPU state.
- Important symbols/configuration:
  - `IXGBE_RXDADV_FCSTAT_SHIFT` documents how FC status bits are packed in receive descriptors.
  - Buffer sizing/limits: `IXGBE_BUFFCNT_MAX`, `IXGBE_FCPTR_ALIGN`, `IXGBE_FCPTR_MAX`, `IXGBE_FCBUFF_{4KB,8KB,16KB,64KB}`, `IXGBE_FCBUFF_{MIN,MAX}`.
  - DDP table sizing: `IXGBE_FCOE_DDP_MAX` and larger `IXGBE_FCOE_DDP_MAX_X550`.
  - `IXGBE_FCOE_DEFTC` fixes default traffic class 3 for FCoE.
  - `IXGBE_FCERR_BADCRC` exposes one FC error bit.
- Key types:
  - `struct ixgbe_fcoe_ddp` tracks a single DDP mapping: transfer length, error bits, scatter-gather metadata, DMA pointer list, and backing `dma_pool`.
  - `struct ixgbe_fcoe_ddp_pool` is per-CPU pool/accounting, with `noddp` and `noddp_ext_buff` counters for fallback paths.
  - `struct ixgbe_fcoe` is adapter-global state: per-CPU pools, refcount, lock, fixed DDP array sized to X550 max, extra DMA buffer, mode flags, and user priority `up`.
- Dependencies: relies on Fibre Channel headers (`fc_fs.h`, `fc_fcoe.h`) plus kernel DMA/scatterlist types brought indirectly from the main driver headers.
- Integration role: pure interface/state header; other ixgbe FCoE code will allocate DDP entries, track buffer exhaustion, and program hardware using these limits.
- Risks/study notes:
  - `ddp[IXGBE_FCOE_DDP_MAX_X550]` bakes in the largest supported table size, so non-X550 devices still carry that allocation cost unless pruned elsewhere.
  - Several constants are hardware-encoding-sensitive; any mismatch with descriptor/NVM programming code would corrupt DDP behavior.
  - `__IXGBE_FCOE_TARGET` suggests target-mode support gating, but no usage is visible here.
