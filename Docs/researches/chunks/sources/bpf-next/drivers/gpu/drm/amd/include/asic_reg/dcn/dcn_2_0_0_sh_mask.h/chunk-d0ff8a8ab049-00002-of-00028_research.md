## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated bitfield-definition header for DCN 2.0 display hardware registers. It provides `#define` macros for field `__SHIFT` and `__MASK` values, so driver code can encode/decode MMIO register fields without hardcoding bit positions. The chunk is strictly data-like: no functions, structs, or logic, but it is ABI-critical because these constants define the software view of hardware register layouts.

The visible content is dominated by DMCU/display-interrupt plumbing. Major register families include:
- `DMCU_UC_INTERNAL_INT_STATUS`, `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `_CONTINUE`, `_2`: raw interrupt occurrence/clear bits for the display microcontroller and related blocks.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK*`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*`: routing/enable/select controls for whether events go to host, the microcontroller, and which UC interrupt path is used.
- `DMCU_PERFMON_INTERRUPT_STATUS*` and matching `..._TO_UC_EN_MASK*` / `..._XIRQ_IRQ_SEL*`: performance-counter interrupt reporting and routing for blocks like `DMU`, `DIO`, `DCCG`, `HUBP`, `DPP`, `WB`, `MPC`, `OPP`, `OPTC`, `DSC`, `MMHUBBUB`.
- `DMCU_DPRX_INTERRUPT_STATUS1` and matching enable/select registers: DisplayPort receiver/AUX/DPHY error and message-timeout interrupt fields.
- `DC_DMCU_SCRATCH`, `MASTER_COMM_*`, `SLAVE_COMM_*`: scratch and host/firmware communication mailbox-style registers.
- `DC_GPU_TIMER_*`: per-display timing start-position and timer-read controls.
- `DISP_INTERRUPT_STATUS` plus long `...CONTINUE*` chains: top-level display interrupt summary bits across OTG/OPTC, HPD/AUX, ABM, perfmon, HUBP flip/vblank/vline/VM faults, MPCC stalls, audio, DPCS, I2C/DDC, and other pipeline events.

Important symbol patterns:
- Most fields appear as paired `...__SHIFT` and `..._MASK`, for example `DMCU_INTERRUPT_STATUS__UC_INTERNAL_INT_OCCURRED__SHIFT` and `...MASK`.
- Many status registers define both `..._OCCURRED` and `..._CLEAR` on the same bit, implying write-one-to-clear semantics rather than separate status/ack bits.
- Several register groups mirror each other across status, enable, and XIRQ-selection namespaces; that symmetry is likely what driver code relies on when routing interrupts.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` chain shows a banked summary-register design, with `...CONTINUE__SHIFT 0x1f` / mask `0x80000000L` used as the “more summary words exist” indicator.
- The chunk starts mid-token (`NT_STATUS__UC_INT_REAL_TIME_INTERRUPT__SHIFT`), so this is clearly only a partial view and should not be treated as the complete file.

Dependencies and integration role:
- This header depends only on the C preprocessor, but operationally it depends on companion register-address headers and register access helpers elsewhere in the AMD display driver.
- It is meant to be included by low-level DCN register programming code that reads interrupt status, clears bits, enables sources, and configures routing between host CPU and DMCU firmware.
- Because names track hardware block instances (`OTG1..6`, `HUBP0..7`, `DCPG_IHC_DOMAIN0..21`, `ABM0/1`, `DIGA..H`), it also acts as a hardware inventory map for this ASIC generation.

Risks:
- These macros are mechanically repetitive and likely generated; a single bad constant would silently misroute or misclear interrupts.
- `..._OCCURRED` and `..._CLEAR` sharing masks is easy for humans to misuse if they assume read-only status semantics.
- The heavy use of continuation/status banks means interrupt handlers must read multiple registers in the right order; missing a `CONTINUE` bank would drop events.
- This file is not self-describing about units or legal values beyond bit width, so safe usage depends on higher-level code respecting hardware programming sequences.

Study notes:
- Read this file as a hardware bitfield catalog, not normal source logic.
- Group fields by register family and by repeated suffixes (`STATUS`, `EN_MASK`, `XIRQ_IRQ_SEL`) to understand control flow.
- Track mirrored instance numbering carefully; many fields differ only by block index.
- The `MASTER_COMM_*` / `SLAVE_COMM_*` and `DC_GPU_TIMER_*` sections are the few non-interrupt areas in this chunk and likely support firmware messaging and display timing synchronization.
