# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_6_1_0_sh_mask.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_6_1_0_sh_mask.h`
Purpose: bitfield definition header for a newer XGMI PCS error-status register with an expanded error model.

Important symbols/configuration:
- Targets `PCS_XGMI3X16_PCS_ERROR_STATUS`.
- Retains older flags (`DataLossErr`, `TrainingErr`, `CRCErr`, `BERExceededErr`, replay/data parity, deskew, timeout/recovery bits).
- Adds newer/error-path-specific bits: `FlowCtrlAckErr`, `RxFifoUnderflowErr`, `RxFifoOverflowErr`, `FlowCtrlCRCErr`, `ReplayAttemptErr`, `SyncHdrErr`, `TxReplayTimeoutErr`, `RxReplayTimeoutErr`, `LinkSubTxTimeoutErr`, `LinkSubRxTimeoutErr`, `RxCMDPktErr`.
- Unlike the 4.0.0 headers shown, there is no visible BER accumulator field; bits extend through `0x1c` as individual error flags.

Dependencies:
- Pure preprocessor content.
- Would need a matching address header elsewhere to be actionable.

Integration role:
- Encodes a richer status surface for newer XGMI hardware generations, likely enabling finer-grained link diagnostics and recovery reporting.

Risks:
- Layout is not backward-compatible with the older 4.0.0 pattern; code reusing old assumptions about high bits or accumulator fields would break.
- Symbol prefix changed from `XGMI0_...` to `PCS_XGMI3X16_...`, so string/identifier-based tooling may need per-generation handling.

Study notes:
- This header is the clearest sign of evolution across ASIC generations in the prompt.
- When studying driver logic, watch for generation-gated decode paths rather than assuming a common bit layout.
