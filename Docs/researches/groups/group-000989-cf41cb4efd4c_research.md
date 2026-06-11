## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_qm_regs.h`
- Purpose: auto-generated MMIO register map for Gaudi `DMA7_QM`, labeled as `QMAN`; this is a pure address-definition header with no logic.
- Important symbols/configuration: registers are grouped by subsystem: `GLBL_*` for global config/status/protection/error state, `PQ_*` for producer queues, `CQ_*` for completion queues, `CP_*` for command processor/message/fence/barrier state, `ARB_*` for arbitration/credits/weights, then `CGM_*`, local range, indirect APB gateway, and global error address/data registers.
- Dependencies: consumers need a separate MMIO access layer and, in practice, matching bitfield/mask definitions from other headers; this file only supplies register offsets.
- Integration role: central hardware ABI for programming DMA7 queue management, including queue ring setup, completion handling, command processor messaging/fences, and arbitration tuning.
- Risks: very high typo/wrong-register risk because many symbols differ only by suffix/index; some names suggest hardware spelling is preserved verbatim (`CHOISE`), so “fixing” names elsewhere would break mapping; misuse of `_LO/_HI`, `_STS`, or per-queue indices can silently target the wrong hardware lane.
- Study notes: the layout is strongly block-structured. Read it as `global -> PQ -> CQ -> CP -> arbitration -> misc`. Queue families are mostly repeated over indices `0..3` or `0..4`, while arbiter credits expand to `0..31`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch0_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_N_DOWN_CH0`, labeled `RTR_CTRL`; it appears to describe one east-north DMA interface “down” routing/control channel.
- Important symbols/configuration: `PERM_SEL`; HBM/SRAM polynomial tables (`HBM_POLY_H3_*`, `SRAM_POLY_H3_*`); scrambling and rate-limit controls (`SCRAM_*`, `RL_*`); end-to-end checking/counters (`E2E_*`); non-linear mapping selectors/banks/offsets (`NON_LIN_EN`, `NL_*`); security/privilege address-range filters for `AW` and `AR`; `RGL_*` latency/token/bank/watchdog controls.
- Dependencies: meant to be included by code that already knows the semantic meaning of each register field and can issue MMIO reads/writes.
- Integration role: per-channel routing/protection configuration for traffic going through this DMA interface slice, especially address-range enforcement and HBM/SRAM mapping behavior.
- Risks: dense replicated register windows (`BASE/MASK`, `LOW/HIGH`, `AW/AR`, `SEC/PRIV`) make off-by-one and wrong-dimension bugs likely; the hardware-facing naming implies consumers must preserve exact constants.
- Study notes: the file breaks down into policy tables, link/error-control knobs, address-remap tables, then large security/privilege range matrices. `CH0` base addresses are in the `0x4E1xxx` range.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch1_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_N_DOWN_CH1`, the sibling `RTR_CTRL` channel to `CH0`.
- Important symbols/configuration: symbol families match `CH0` almost exactly: permission selection, HBM/SRAM polynomial registers, scrambling/rate limiting, E2E enable and counter registers, non-linear SRAM/HBM mapping, security/privilege range tables for `AW`/`AR`, and `RGL_*` timing/token controls.
- Dependencies: same model as `CH0`: requires external MMIO helpers and field semantics from elsewhere.
- Integration role: second per-channel control surface for the same east-north DMA interface block, likely programmed in parallel with channel 0 but at a distinct base address window.
- Risks: near-duplicate of `CH0` with only address and symbol-prefix changes; accidental cross-channel use is a realistic maintenance hazard. The large indexed matrices amplify copy/paste errors.
- Study notes: compare this file against `dma_if_e_n_down_ch0_regs.h` structurally, not line-by-line. The main thing to remember is identical register families shifted into the `0x4E2xxx` address region.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_regs.h`
- Purpose: auto-generated top-level register map for `DMA_IF_E_N`, labeled `DMA_IF`; this is the parent block for the east-north interface, distinct from the per-channel `down_ch*` router-control headers.
- Important symbols/configuration: global HBM credit counters and limiters (`HBM*_CRED_CNT`, `HBM_LIMITER_*`, `HBM_CRED_EN_*`); large access-policy windows for `SOB`, `DMA0`, and `DMA1` split into `MIN/MAX` and `R/W`, `PROT/PRIV`; hit/status registers (`*_HIT_*`); binning/CG controls (`*_BIN`, `SOB_CG_EN`); HBM I2C address and misc registers.
- Dependencies: this header defines only addresses; usable only with separate MMIO access code and whatever interprets `PROT`, `PRIV`, `SOB`, and bin semantics.
- Integration role: block-level policy and throttling surface for the DMA interface, covering credits, protection/privilege filtering, and diagnostic hit reporting for internal clients like `SOB`, `DMA0`, and `DMA1`.
- Risks: the repeated protection matrices are easy to misuse because only the client name and access class change; writing the wrong `MIN/MAX` half or read/write half would invert access policy.
- Study notes: unlike the `down_ch*` files, this one is less about routing tables and more about global crediting plus coarse access-control envelopes. The repeated pattern is `client -> min/max -> prot/priv -> read/write`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch0_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_S_DOWN_CH0`, another `RTR_CTRL` block, but for east-south instead of east-north.
- Important symbols/configuration: same families as the east-north channel headers: permission selection, HBM/SRAM polynomial tables, scrambling and rate limiting, E2E enable/size/counter state, non-linear mapping controls, `AW`/`AR` security and privilege range windows, and `RGL_*` watchdog/token controls.
- Dependencies: pure constant definitions; depends on external register access and field decoding.
- Integration role: per-channel routing/protection configuration for the east-south DMA interface path, likely analogous to the north-side channel with a different hardware base.
- Risks: because structure matches the north-side header closely, wrong-header inclusion can look correct at compile time while programming a different hardware block; `AW` vs `AR` and `SEC` vs `PRIV` mixups remain a major hazard.
- Study notes: this is best understood as the south-side clone of `dma_if_e_n_down_ch0_regs.h`, relocated into the `0x4A1xxx` address space.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch1_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_S_DOWN_CH1`, the second east-south routing/control channel.
- Important symbols/configuration: identical conceptual groups to `CH0`: `PERM_SEL`, polynomial tables, `SCRAM_*`, `RL_*`, `E2E_*`, non-linear mapping (`NL_*`), `RANGE_*` security/privilege filters for write/read address channels, and `RGL_*` latency/token/watchdog registers.
- Dependencies: intended for inclusion by low-level driver code that already knows how to interpret these register groups.
- Integration role: channel-1 control plane for the east-south DMA path; likely one of the hardware programming surfaces used when bringing up or validating DMA routing and protection.
- Risks: same as the other channel headers, with especially high confusion potential versus `E_S_DOWN_CH0` and `E_N_DOWN_CH1` because naming differs by only one axis.
- Study notes: this file is structurally identical to the other `down_ch1` header, with addresses moved into `0x4A2xxx`. Treat it as a replicated register bank, not an independent design.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_regs.h`
- Purpose: auto-generated top-level register map for `DMA_IF_E_S`, the east-south parent `DMA_IF` block.
- Important symbols/configuration: global HBM credit counters/limiters, `SOB`/`DMA0`/`DMA1` protection and privilege min/max windows, hit-report registers, bin-selection registers, `SOB_CG_EN`, and HBM I2C/misc controls.
- Dependencies: same pattern as `dma_if_e_n_regs.h`; this is address metadata only, not executable logic.
- Integration role: parent block configuration/diagnostic surface for the east-south DMA interface, complementing the per-channel router-control headers.
- Risks: broad register repetition makes semantic mistakes easy, especially when switching between `E_N` and `E_S` blocks; because these are hardware ABI constants, any generator/spec drift would have system-wide impact.
- Study notes: this file mirrors `dma_if_e_n_regs.h` almost exactly, but with a south-side base (`0x4Axxxx`). For study, map the repeated pattern once, then track only the block prefix and address-space shift.
