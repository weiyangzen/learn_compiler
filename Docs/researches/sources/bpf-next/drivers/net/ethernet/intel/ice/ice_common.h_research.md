# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_common.h

Source group: `group-002495-9bdf49818032`
Grouped report: `Docs/researches/groups/group-002495-9bdf49818032_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_common.h`
Purpose: declaration header for the ICE hardware/common control layer, plus a small set of hardware register/bitfield definitions related to FEC and CGU access.

Important symbols/configuration:
- Constants for FEC sideband access: `FEC_CORR_*`, `FEC_UNCORR_*`, `FEC_RECEIVER_ID_*`.
- CGU register/field definitions: `ICE_CGU_R9`, `ICE_CGU_R16`, `ICE_CGU_R19`, `ICE_CGU_R22`, `ICE_CGU_R23`, `ICE_CGU_R24`, `ICE_CGU_*` bit masks.
- Exported lifecycle APIs: `ice_init_hw`, `ice_deinit_hw`, `ice_reset`, `ice_get_caps`, `ice_clear_pxe_mode`.
- Exported AQ/SBQ interfaces: `ice_aq_send_cmd`, `ice_sq_send_cmd`, `ice_sbq_rw_reg`, many PHY/link/CGU/GPIO/I2C/RSS helpers, queue scheduler APIs, replay APIs, and queue-context read/write helpers.
- Exposes global serialization primitive `extern struct mutex ice_global_cfg_lock_sw`.

Dependencies:
- Pulls in the major ICE type/config headers: `ice.h`, `ice_type.h`, `ice_nvm.h`, `ice_flex_pipe.h`, `ice_parser.h`, `ice_switch.h`, `ice_fdir.h`, plus `virtchnl` and Linux bitfield helpers.

Integration role:
- Serves as the central hardware-control API surface for the rest of the driver.
- Encodes which `ice_common.c` facilities are intended for cross-file use, especially firmware AQ calls, scheduler/VSI queue control, and link/PHY configuration.

Risks:
- This header is large and broad; it exposes many firmware-facing primitives directly, so call-site discipline matters more than type-level restriction.
- ABI-sensitive helpers like `ice_pack_txq_ctx`/`ice_pack_txtime_ctx` are exported; callers can build hardware payloads directly, which increases coupling to exact bit layouts.

Study notes:
- Useful as an index of control-plane capabilities: group declarations mentally into init/reset, AQ transport, PHY/link, queue/scheduler, telemetry, and auxiliary device access.
- The register macros here matter when reviewing CGU/FEC/sideband code paths in `ice_common.c`; they are part of the visible hardware contract in this subset.
