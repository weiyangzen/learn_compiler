# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_cfg_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_cfg_regs.h`
This is the `TPC5_CFG` counterpart to the TPC4 config header: same auto-generated structure, different base addresses. It is another raw MMIO offset table with no executable logic.

Important symbols/configuration:
- Repeats the same families as TPC4: `KERNEL_TENSOR_{0..15}_*`, kernel sync/base/TID/config/id, `SRF_0..31`, execution/debug/interrupt/rate-limit/LUT/MBIST registers, then mirrored `QM_TENSOR_{0..15}_*`, QM sync/base/TID/config/id, and `QM_SRF_0..31`.
- The first visible base moves from `0xF06400` in TPC4 to `0xF46400` here, indicating a per-instance register window shift.

Dependencies/integration role:
- Serves the same integration purpose as `tpc4_cfg_regs.h`, but for the TPC5 hardware instance.
- Consumer code can likely share programming logic and swap only the instance-specific header/base selection.

Risks:
- The near-identical layout across TPC4/TPC5 makes wrong-header inclusion or wrong base constant selection a realistic bug.
- Split `_LOW`/`_HIGH` addresses and many repeated dim/stride registers still require careful ordering by caller code.
- Typographical macro names remain part of the interface and should not be normalized.

Study notes:
- Treat this as a clone of TPC4 CFG with a +`0x400000` block offset.
- If researching driver behavior, focus on common register families rather than re-reading every repeated define.
