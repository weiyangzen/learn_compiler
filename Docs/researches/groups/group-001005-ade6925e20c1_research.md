## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_masks.h`
- Auto-generated bitfield catalog for the `PDMA0_QM` block; it defines `*_SHIFT`/`*_MASK` macros for programming and decoding queue-manager registers rather than any executable logic.
- Important groups are global enable/stop/error control (`GLBL_CFG*`, `GLBL_ERR_*`, `GLBL_STS*`), per-queue state for PQ/CQ/CP, command-processor fence/barrier state, arbitration (`ARB_*`), ARC-facing CQ/AXI override controls, address/range overrides, rate limiting, and performance counters.
- Its direct dependency is the companion address map in `pdma0_qm_regs.h`; integration is via low-level MMIO helpers that combine `mmPDMA0_*` register addresses with these masks. Main risks are silent misuse from raw macros, many near-duplicate fields (`*_4`, queue-indexed variants), reserved bits that must stay untouched, and the “do not edit” nature implying changes must come from the generator/source spec.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_regs.h`
- Auto-generated register address map for the `PDMA0_QM` hardware block, exposing absolute MMIO offsets as `mmPDMA0_QM_*` macros.
- The layout shows the block structure clearly: global config/error registers first, then indexed producer/completion queues, CP message/fence state, PQC, arbitration tables, ARC CQ support, AXUSER-related message bases/CIs, and tail-end debug/perf/rate-limit registers.
- It integrates with `pdma0_qm_masks.h`: driver code needs both the address macro and the corresponding field masks. Study note: the repeated numbered registers reveal hardware multiplicity (four PQs, five CQs, many arbitration slots). Risk is mostly address-selection mistakes across similarly named indexed macros.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_core_ctx_axuser_regs.h`
- Auto-generated address definitions for the `PDMA1_CORE_CTX_AXUSER` block, which appears dedicated to AXI user/context metadata programming for a PDMA1 core context.
- Key symbols cover host-bus AXUSER components such as `HB_ASID`, MMU bypass, ordering/no-snoop, QoS, emem/core selectors, end-to-end coordination, read/write override low/high words, and LB coordination/lock/override.
- Integration role is narrow but important: this header gives the MMIO endpoints for per-context AXUSER policy setup. With no mask companion shown here, consumers likely treat these as whole-register writes. Main risk is writing security/context-routing knobs incorrectly, especially because a similarly named nonsecured QM block exists nearby.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_qm_axuser_nonsecured_regs.h`
- Auto-generated MMIO address map for the `PDMA1_QM_AXUSER_NONSECURED` block, paralleling the AXUSER/context programming style of the core-context header but for a non-secured QM-facing instance.
- Important registers mirror the same categories: ASID, MMU bypass, ordering/snoop/atomic/QoS, end-to-end coordination, HB read/write overrides, and LB override/lock controls.
- Integration-wise this is a policy/config surface for a specific trust domain of PDMA1 queue-manager traffic. Study note: the near-1:1 naming match with `pdma1_core_ctx_axuser_regs.h` suggests a shared programming model across secure/context variants. Risk is confusing the secured/core-context and nonsecured/QM address spaces because names differ only in the middle qualifiers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_masks.h`
- Auto-generated bitfield definitions for the `PMMU_HBW_STLB` block, covering the high-bandwidth-side shared TLB and its cache/invalidation control.
- Important fields span STLB busy/ASID/hop base registers, cache invalidation parameters, feature enables (`LOOKUP_EN`, `BYPASS`, follower/caching bits), AXI cache attributes, hop configuration, full/range invalidation, memory-cache invalidation state, per-hop set thresholds, multi-hit interrupt mask, L0 cache settings, and ASID scrambler polynomial programming.
- It depends on the companion address map `pmmu_hbw_stlb_regs.h`. Integration role is MMU/TLB control-plane programming. Main risks are subtle hardware-state sequencing issues: invalidation requires correct producer/consumer/set parameters, cache/bypass bits are packed densely, and the scrambler/polynomial registers are easy to misprogram because they are numerous and uniform.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_regs.h`
- Auto-generated register offset list for the `PMMU_HBW_STLB` unit, defining where the STLB/MMU control registers live in MMIO space.
- The address layout mirrors the mask header: initial status and hop-base registers, invalidation and cache-control windows, threshold/interrupt control, range invalidation, then the ASID scrambler control plus a run of polynomial matrix registers.
- Integration is straightforward with `pmmu_hbw_stlb_masks.h`; together they form the full programming surface for STLB configuration and maintenance. Study note: the register order hints at operational phases: configure, invalidate/observe, then optionally harden via ASID scrambling. Risk is low-level maintenance code targeting the wrong invalidation register because several names differ only by suffix.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_pif_regs.h`
- Auto-generated address map for the `PMMU_PIF` block, which appears to be the PMMU-facing interconnect/port interface rather than translation state itself.
- Important registers cover credit thresholds, separation/credit-disabling, rate limiter controls, arbitration, clock gating, SPI/SEI interrupt cause/mask/clear registers, debug buffer counters/full flags, E2E routing config, and base/mask windows for PMMU/PCI/TPC/DEC targets plus corresponding debug regions.
- Integration role is interconnect flow-control and routing configuration around the PMMU. There is no mask file in this prompt, so either whole-register writes or masks from elsewhere are expected. Risk notes: the PCI base/mask naming order is not perfectly intuitive (`PCI0`, `PCI2`, `ADDR_MASK_PCI1`, `BASE_ADDR_PCI1`, `ADDR_MASK_PCI2`), so consumers must not assume sequential naming semantics.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_masks.h`
- Auto-generated bitfield definitions for `PSOC_ETR`, an embedded trace router/sink register block consistent with ARM CoreSight ETR-style terminology.
- Key fields program capture size/status, read/write pointers, trigger and mode control, AXI/cache/protection settings, DBA low/high buffer addresses, formatter/flush control, integration-test registers, claim/lock/authentication state, and device/peripheral/component identification fields.
- It pairs with `psoc_etr_regs.h` and would be used by firmware/driver trace plumbing. Risks are typical for trace blocks: control bits are sparse and stateful, lock/auth fields can block writes, and several identification registers are read-only despite looking like normal fields.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_regs.h`
- Auto-generated MMIO address definitions for the `PSOC_ETR` trace block.
- The addresses expose a conventional ETR register layout: buffer sizing/status/pointers first, AXI and formatter controls next, then integration-test and identification/claim/lock registers near the end of the region.
- Integration is with `psoc_etr_masks.h`; together they define the full trace-buffer control surface for PSOC firmware or driver bring-up/debug. Study note: the identification register run at the end is useful for recognizing standard IP layout versus Habana-specific control registers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_masks.h`
- Auto-generated bitfield map for the very large `PSOC_GLOBAL_CONF` block; this is a central SoC-control header rather than a single-function peripheral.
- Important content spans boot sequencing and reset causes, PCIe/PRSTN control, scratchpads/semaphores, interrupt aggregation, SPI/QSPI boot/DMA/write-without-open flows, pad mux/default/voltage config, isolation controls, ASIF/APB request-response machinery, ADC sampling/STM controls, memory copy engine, AXI split/override settings, scrambler configuration, drain/terminate-read controls, and many platform bring-up/debug hooks.
- Integration role is broad system orchestration for the Gaudi2 PSOC environment, with `psoc_global_conf_regs.h` providing addresses. Risks are correspondingly high: many fields are security-, boot-, or reset-sensitive; several registers encode masks and status in the same word; repeated arrayed resources (scratchpad, semaphore, pad cfg) invite indexing mistakes; and the header is too broad to safely treat without strict register-by-register discipline.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_regs.h`
- Auto-generated address map for `PSOC_GLOBAL_CONF`, exposing the full MMIO layout of the PSOC global control block.
- The register ranges reveal major subsystems: early boot/reset control, large scratchpad and semaphore arrays, interrupt/status/debug windows, SPI/QSPI boot helpers, strap and pad configuration arrays, isolation and ASIF/APB blocks, scrambler/ADC controls, terminate-read and mem-copy engines, AXI split/drain logic, and final ECO/DFT controls.
- This file is the address-side companion to `psoc_global_conf_masks.h`. Study notes: the heavy use of numbered arrays (`SCRATCHPAD_*`, `PAD_*`, `ADC_*`) suggests code should generate indices rather than hardcode single registers. Main risk is maintainability: the space is huge, names are long and similar, and a wrong register choice can affect boot, power/isolation, or systemwide routing rather than a local peripheral.
