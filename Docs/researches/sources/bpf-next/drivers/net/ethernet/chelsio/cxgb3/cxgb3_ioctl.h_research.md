# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ioctl.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ioctl.h`
- Purpose: legacy driver-specific ioctl ABI definitions for cxgb3 management and diagnostics.
- Important symbols/configuration: ioctl command enum (`CHELSIO_GETMTUTAB`, `CHELSIO_LOAD_FW`, `CHELSIO_SET_TRACE_FILTER`, `CHELSIO_*QSET*`, etc.), context type enum, and payload structs (`ch_reg`, `ch_cntxt`, `ch_desc`, `ch_mem_range`, `ch_qset_params`, `ch_pktsched_params`, `ch_mtus`, `ch_pm`, `ch_tcam`, `ch_tcb`, `ch_tcam_word`, `ch_trace`); `SIOCCHIOCTL` is based on `SIOCDEVPRIVATE`.
- Dependencies: constants like `NMTUS`, `TCB_SIZE`; Linux net ioctl namespace via `SIOCDEVPRIVATE`.
- Integration role: user-visible control/inspection ABI for privileged tooling talking to the driver through netdevice ioctls.
- Risks: this is a stable ABI surface in practice; many structs have fixed-width fields and packed semantic expectations, so layout changes are compatibility breaks. `struct ch_mem_range` uses a trailing flexible buffer and version field, so callers must size allocations correctly.
- Study notes: compare with `cxgb3_ctl_defs.h`: that file is kernel-internal control dispatch, this file is explicit userspace ioctl framing.
