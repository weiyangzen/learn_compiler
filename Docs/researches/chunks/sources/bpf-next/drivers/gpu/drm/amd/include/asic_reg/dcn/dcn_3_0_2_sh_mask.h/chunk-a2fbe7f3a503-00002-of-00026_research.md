## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

Partial auto-generated register-definition header for AMD DCN 3.0.2 display hardware. This chunk is entirely preprocessor constants mapping register field names to bit positions (`__SHIFT`) and bitmasks (`_MASK`), so its purpose is to let driver code compose/extract MMIO register values without hardcoding literals.

Important visible symbol groups:
- `DMCU_INTERRUPT_STATUS*`, `DMCU_INTERRUPT_TO_UC_EN_MASK*`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*`: interrupt status, enable, and routing fields for DMCU-facing events. Visible events include OTG range timing updates, `VBLANK*`, ABM readiness/update signals, DCPG IHC domain power up/down, DCCG VSYNC count events, and DCIO DPCS TX interrupts.
- `MASTER_COMM_*`, `SLAVE_COMM_*`, `DC_DMCU_SCRATCH`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, `DMCU_UC_CLK_GATING_CNTL`, `DMCU_INT_CNT*`: mailbox/scratch/control/counter style registers used for host <-> microcontroller communication, firmware bookkeeping, and interrupt counting.
- `DMCU_PERFMON_INTERRUPT_*`: perf-counter interrupt status/enable/routing for many display blocks (`DMU`, `DIO`, `DCCG`, `HUBP*`, `HUBBUB`, `DPP*`, `WB*`, `MPC`, `OPP`, `OPTC`, `HDA`, `DSC*`, `MMHUBBUB`).
- `DMCU_DPRX_INTERRUPT_*`: DisplayPort receiver/AUX interrupt fields for MSA/VBID/SDP receipt, vertical interrupts, PHY error thresholds, AUX/I2C/CPU interrupts, and AUX message timeouts.
- `DC_GPU_TIMER_*` and `DISP_INTERRUPT_STATUS*` under `addressBlock: dce_dc_dmu_ihc_dispdec`: display timing start-position programming plus a long paged interrupt-status namespace covering OTG/IHC, DP fast training, HPD/AUX, writeback overflow, perfmon interrupts, flip/vblank/vline/timeout events, DRR timing updates, DCPG power events, audio endpoint events, and I2C/DDC activity.

Dependencies and integration role:
- This header has no executable logic; it depends on surrounding driver code to supply register addresses and read/modify/write helpers.
- The naming strongly implies pairing with address headers and generic field macros such as “write `value << SHIFT` masked by `MASK`”.
- It is ABI/tooling relevant because these constants are the contract between software and fixed hardware register layouts; mistakes propagate directly into MMIO programming.

Risks:
- Many fields intentionally reuse the same bit for `*_OCCURRED` and `*_CLEAR`; callers must know whether the register is read-only status, write-1-to-clear, or dual-purpose.
- The file is highly repetitive and spans continued register pages (`...CONTINUE`, `_1`, `_2`, etc.), so off-by-one register-family mixups are easy during manual use.
- Similar event families exist in parallel namespaces (`DISP_INTERRUPT_STATUS*` vs `DMCU_INTERRUPT_STATUS*`, perfmon vs DPRX vs ABM), which increases copy/paste risk.
- As a generated header, manual edits would be fragile unless the generation source is updated.

Study notes:
- Treat each register block as a table: field name, bit index, bitmask. The useful mental model is “status / enable / route” triplets repeated across hardware sub-blocks.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` series is effectively a paged interrupt map for the display pipeline; tracing one event across the pages is a practical way to understand interrupt topology.
- The `DC_GPU_TIMER_START_POSITION_*` fields show how per-display timing hooks are encoded compactly in 3-bit slices per display pipe.
- For reverse reading, start from suffixes: `__SHIFT` tells placement, `_MASK` tells width, and prefixes tell the hardware domain.
