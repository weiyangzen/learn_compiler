## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_axuser_regs.h`
- Purpose: auto-generated MMIO address map for the `DCORE0_TPC0_CFG_AXUSER` block, which programs AXI `AXUSER` sideband attributes for TPC0 configuration traffic.
- Important symbols: `HB_*` registers cover high-bandwidth attributes such as `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_QOS`, and read/write override pairs; `LB_*` covers low-bandwidth coordination/lock/override; `E2E_COORD` suggests end-to-end routing metadata.
- Dependencies/integration: meant to be included by Gaudi2 driver code that performs raw MMIO writes; semantically pairs with other TPC config/QM register maps and any external bitfield definitions for AXUSER programming.
- Risks/study notes: no field masks are provided here, only register addresses; write ordering matters for split override low/high registers; this is duplicated hardware-template output, so compare carefully against sibling AXUSER blocks rather than editing locally.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_regs.h`
- Purpose: register map for the TPC “non-tensor descriptor” portion of a kernel launch, holding code addressing, thread-index dimensions, kernel metadata, and scalar register file preload state.
- Important symbols: `KERNEL_BASE_ADDRESS_{LOW,HIGH}`, `TID_BASE_DIM_*`, `TID_SIZE_DIM_*`, `KERNEL_CONFIG`, `KERNEL_ID`, `POWER_LOOP`, `SRF_0..31`, `KERNEL_ID_INC`, and `TID_BASE_SIZE_HIGH_DIM_*`.
- Dependencies/integration: works with the main TPC config block and tensor descriptor blocks to fully describe a kernel dispatch; the `SRF_*` sequence is likely consumed as initial scalar state by the TPC execution pipeline.
- Risks/study notes: many values are split across low/high or base/size-high registers, so descriptor packing must match hardware bit layout exactly; only one descriptor instance is visible here, so arraying is external.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_tensor_0_regs.h`
- Purpose: register map for tensor descriptor slot 0 of a TPC kernel configuration.
- Important symbols: `BASE_ADDR_{LOW,HIGH}`, `PADDING_VALUE`, `TENSOR_CONFIG`, per-dimension `DIM_{0..4}_{SIZE,STRIDE}`, `PREF_STRIDE`, and `DIM_*_SIZE_STRIDE_HIGH`.
- Dependencies/integration: complements the non-tensor kernel descriptor in `dcore0_tpc0_cfg_kernel_regs.h`; driver code must combine these tensor settings with kernel/TID state before executing the TPC.
- Risks/study notes: size/stride high-word registers imply packed upper bits rather than separate 64-bit values; only tensor 0 is present in this subset, so broader tensor-slot layout must be inferred elsewhere, not here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_masks.h`
- Purpose: bitfield definitions for the top-level `DCORE0_TPC0_CFG` register block.
- Important symbols: masks cover clocking and stalls (`CLK_EN`, `STALL_ON_ERR`), rate limiting, cache/TSB/MTRR settings, rounding/FP mode, AXI protections, execution commands (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`), interrupt state, opcode execution packing, and status/perf counters.
- Dependencies/integration: directly pairs with `dcore0_tpc0_cfg_regs.h`; low-level code uses the register addresses from that file and these shift/mask constants to compose or decode fields.
- Risks/study notes: generated masks are mechanically correct-looking but provide no type safety and no reset/default semantics; indexed registers such as `CGU_CPE_*`, locks, MTRRs, and LUT bases require external bookkeeping to avoid writing the wrong slot.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_regs.h`
- Purpose: queue-manager-facing copy of the TPC non-tensor descriptor register layout.
- Important symbols: mirrors the kernel descriptor fields: kernel base address, five TID base/size pairs, `KERNEL_CONFIG`, `KERNEL_ID`, `POWER_LOOP`, `SRF_0..31`, `KERNEL_ID_INC`, and dimension high-bit registers.
- Dependencies/integration: likely the submission-side staging area used by QMAN before the descriptor is consumed by the TPC execution engine; structurally matches `dcore0_tpc0_cfg_kernel_regs.h`.
- Risks/study notes: same packing hazards as the kernel descriptor; because the layout is duplicated with a different base, software should avoid ad hoc hardcoding and instead treat the two blocks as parallel views of the same descriptor schema.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_sync_object_regs.h`
- Purpose: minimal QM sync-object register map adjacent to the TPC QM descriptor space.
- Important symbols: `ADDR` and `MESSAGE`.
- Dependencies/integration: likely used by queue-manager completion/signaling flows so a submitted workload can write a completion message or synchronization object update.
- Risks/study notes: semantics are not encoded beyond names; ordering between address and message writes is hardware-defined elsewhere, so driver code must not assume plain MMIO store ordering is sufficient.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_tensor_0_regs.h`
- Purpose: QM-side tensor descriptor 0 register map for TPC submissions.
- Important symbols: exact tensor-schema mirror of the config-side tensor block: base address, padding/config, dimension sizes/strides, preferred stride, and high-bit packing registers.
- Dependencies/integration: pairs with `dcore0_tpc0_cfg_qm_regs.h` to describe a full queued TPC launch; the duplicated schema implies software can serialize one descriptor format into either execution or queue-manager aperture.
- Risks/study notes: split/high registers remain the main correctness hazard; as with the config-side file, this subset exposes only tensor slot 0.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_regs.h`
- Purpose: full address map for the main `DCORE0_TPC0_CFG` control block.
- Important symbols: broad coverage includes identity/config (`TPC_COUNT`, `TPC_ID`), gating and rate limit, TSB/MTRR tables, cache/LUT/protection registers, execution controls (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`), interrupt/status registers, and perf counters.
- Dependencies/integration: this is the central MMIO surface for TPC0 control and pairs directly with `dcore0_tpc0_cfg_masks.h`; subordinate descriptor/AXUSER/special blocks nearby complete the programming model.
- Risks/study notes: several commands are side-effectful and likely write-one-trigger; many indexed registers encode arrays as numbered macros, so loop bounds must come from hardware knowledge, not filename assumptions.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_special_regs.h`
- Purpose: generic “special regs” aperture for the TPC config domain, mainly private, spare, security, and ECC-related control/status.
- Important symbols: `GLBL_PRIV_0..31`, `MEM_GW_*`, `MEM_ECC_*`, `GLBL_ERR_*`, `GLBL_SPARE_*`, and `GLBL_SEC_0..31`.
- Dependencies/integration: likely used by bring-up, debug, RAS, and privileged firmware/driver paths rather than normal dispatch programming.
- Risks/study notes: register names are generic and hardware-specific, so misuse is easy; ECC/error-mask registers usually have sticky/clear semantics not visible here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_busmon_0_regs.h`
- Purpose: bus monitor register map for one EML/BMON instance associated with TPC0.
- Important symbols: configuration/reset/interrupt (`CR`, `REG_RESET`, `INT_CLR`), trigger thresholds, four start/end address windows, ID and user/attribute filters, capture/release controls, bandwidth/latency statistics, snapshots, and CoreSight identification registers.
- Dependencies/integration: fits into performance-debug tooling around the TPC data path; software can arm address/ID windows and later read captured counters or snapshots.
- Risks/study notes: counters and capture windows are stateful; snapshot and release semantics matter; the CoreSight ID tail confirms this is instrumentation hardware, not normal datapath control.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_etf_regs.h`
- Purpose: embedded trace FIFO (ETF) register map for the TPC0 EML trace path.
- Important symbols: buffer/status pointers (`RRP`, `RWP`, `RWD`, `RRD`), trigger/control/mode fields, flush/formatter registers (`FFSR`, `FFCR`), integration test registers, lock/claim/auth registers, and peripheral/component IDs.
- Dependencies/integration: receives trace data from upstream STM/funnel fabric and exposes a buffered CoreSight sink for debug software.
- Risks/study notes: ETF blocks typically require unlock through `LAR` before programming; reading/writing buffer pointers with tracing active can race with hardware.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_funnel_regs.h`
- Purpose: CoreSight funnel register map that multiplexes trace inputs into a single output.
- Important symbols: `CTRL_REG`, `PRIORITY_CTRL_REG`, integration ATB registers, `ITCTRL`, claim/lock/auth registers, and ID registers.
- Dependencies/integration: sits between trace producers and sinks such as ETF; priority and enable settings determine which trace stream is forwarded under contention.
- Risks/study notes: programming is sensitive to lock state and can silently fail if the funnel remains locked; only addresses are present, so field semantics must come from external docs.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_spmu_regs.h`
- Purpose: system PMU/performance-monitor unit register map for TPC0 EML instrumentation.
- Important symbols: event counters `PMEVCNTR0..5`, cycle counter low/high, event-type selectors `PMEVTYPER0..5`, status/overflow registers, enable/interrupt-set-clear registers, `PMCR_EL0`, and standard PMU lock/ID registers.
- Dependencies/integration: software profiling stacks can configure event types, enable counters, sample overflow, and correlate with trace infrastructure.
- Risks/study notes: 64-bit counters are split low/high; overflow and status registers usually require careful read/clear ordering; event-number meanings are not encoded here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_stm_regs.h`
- Purpose: System Trace Macrocell register map for software/hardware trace emission.
- Important symbols: DMA trace controls, hardware event enable/trigger/status registers, stimulus-port control, timing/sync/feature registers, integration ATB registers, and CoreSight lock/auth/ID space.
- Dependencies/integration: provides a programmable trace source that can feed the funnel/ETF path; likely used for firmware or low-level driver tracepoints.
- Risks/study notes: STM blocks are rich in side effects and often require enable sequences; without bitfields in this file, consumers must rely on a separate spec to avoid clobbering unrelated trace modes.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_arc_aux_regs.h`
- Purpose: large ARC auxiliary control/register map for the TPC0 queue-manager embedded ARC processor and its bus interfaces.
- Important symbols: ARC run/halt/reset/debug, address-window base/offset registers for SRAM/PCIe/CFG/HBM, context IDs, software interrupts, SEI/REI/ECC status, scratchpads, CBU/LBU AXI user/cache/prot/lock overrides, DCCM queue management arrays, LBW/CBU fork windows, region config, and ordering controls.
- Dependencies/integration: this is the firmware-facing control plane for the QMAN ARC; it bridges embedded control software, DCCM queues, and the external memory fabric.
- Risks/study notes: the block is security- and correctness-sensitive because it exposes address mapping, interrupt routing, and bus-override knobs; many arrays are encoded as numbered macros, so abstraction in driver/firmware code is essential.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_axuser_nonsecured_regs.h`
- Purpose: AXUSER programming surface for non-secured QMAN transactions.
- Important symbols: same AXUSER schema as other blocks: `HB_*`, `E2E_COORD`, read/write override pairs, and `LB_*`.
- Dependencies/integration: lets the queue manager emit non-secure traffic with programmable ASID, snoop/order, QoS, and override metadata; likely used alongside QMAN global config.
- Risks/study notes: “NONSECURED” makes access-class mistakes more damaging; only addresses are exposed, so software must know which fields are legal in secure vs non-secure modes.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_cgm_regs.h`
- Purpose: tiny clock-gating manager register map for the TPC0 queue manager.
- Important symbols: `CFG`, `STS`, and `CFG1`.
- Dependencies/integration: likely controls and reports clock-gating policy for the QM block and is used during power-management or bring-up flows.
- Risks/study notes: minimal naming means semantics are opaque without field masks or spec text; writes here can affect liveness if clocks are disabled at the wrong time.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_regs.h`
- Purpose: primary register map for the TPC0 queue manager (`QMAN`) block.
- Important symbols: global config/error space, producer/completion queues (`PQ_*`, `CQ_*`), command processor state/fences/barriers, PQC staging, arbitration weights/credits, ARC CQ integration, address-base overrides, rate limiting, indirect APB gateway, SEI/error status, and perf counters.
- Dependencies/integration: central control plane for enqueueing work, tracking completions, feeding the ARC/QM firmware path, and arbitrating memory traffic; related files provide AXUSER, CGM, and ARC auxiliary sub-blocks.
- Risks/study notes: this file mixes many logical subsystems under one aperture; indexed queues and split 64-bit addresses dominate correctness risk; command-processor and arbitration registers likely have strong sequencing requirements.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_dec_regs.h`
- Purpose: AXUSER register map for the VDEC bridge controller’s decoder client path.
- Important symbols: standard `HB_*`, `E2E_COORD`, override low/high pairs, and `LB_*`.
- Dependencies/integration: used to tune decoder-generated AXI metadata on the bridge’s high- and low-bandwidth interfaces.
- Risks/study notes: functionally identical schema to other AXUSER clients with a different base address; per-client divergence in software defaults is the main maintenance hazard.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h`
- Purpose: AXUSER register map for the VDEC bridge abnormal MSI-X path.
- Important symbols: same AXUSER field set as other bridge clients, with dedicated registers for ASID, snoop/order, QoS, overrides, and LB controls.
- Dependencies/integration: supports MSI-X write traffic attributed to the abnormal interrupt channel.
- Risks/study notes: repeated schema suggests code generation or templating should be used in consumers; writing the wrong client block would mis-tag interrupts rather than main decoder traffic.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h`
- Purpose: AXUSER programming surface for the VDEC bridge L2C MSI-X path.
- Important symbols: `HB_ASID`, ordering/snoop controls, QoS, end-to-end coord, and LB override/lock fields.
- Dependencies/integration: allows independent AXI-user metadata policy for L2C interrupt/completion traffic.
- Risks/study notes: all semantics are inferred from naming only; software should treat these blocks as separate routing endpoints even though the register schema is identical.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h`
- Purpose: AXUSER register map for the VDEC bridge normal MSI-X path.
- Important symbols: the usual high-bandwidth and low-bandwidth AXUSER fields plus read/write override registers.
- Dependencies/integration: distinct client-specific programming point for normal MSI-X signaling.
- Risks/study notes: risk is mostly configuration drift across nearly identical MSI-X client blocks; address-only headers give no safeguard against mixing them up.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h`
- Purpose: AXUSER register map for the VCD MSI-X client on the VDEC bridge.
- Important symbols: same AXUSER schema as sibling MSI-X and decoder blocks.
- Dependencies/integration: used when VCD-related interrupt/completion traffic needs its own AXI metadata settings.
- Risks/study notes: another replicated block where correctness depends on selecting the right base address for the right client.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_masks.h`
- Purpose: bitfield definitions for the VDEC bridge control block.
- Important symbols: masks cover clock/idle/graceful-stop control, interrupt causes and masks, AXI protocol violation causes, per-client GIC/MSI-X flow and wait counters, decoder APB/HBW/LBW protection setup, statistics/free-run counters, AXI split configuration, hardware-event tracing, and terminal error-response policies.
- Dependencies/integration: directly pairs with `dcore0_vdec0_brdg_ctrl_regs.h`; consumers use this file to encode/decode the bridge controller’s register fields.
- Risks/study notes: repeated per-client field families increase chances of copy/paste mistakes; some fields are sticky error indicators or clear bits, but that lifecycle is not visible here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_regs.h`
- Purpose: full MMIO register map for the `DCORE0_VDEC0_BRDG_CTRL` block controlling the video-decoder bridge.
- Important symbols: control/status groups for CGM/idle/graceful stop, interrupt and AXI-violation handling, decoder protection and legal AXSIZE policy, per-client VCD/L2C/NRM/ABNRM interrupt and MSI-X handling, counters, HW-event tracing, and AXI split/termination behavior.
- Dependencies/integration: central bridge-control surface for routing decoder traffic, MSI-X traffic, and fault handling; logically paired with the AXUSER client headers and `dcore0_vdec0_brdg_ctrl_masks.h`.
- Risks/study notes: the file mixes policy, telemetry, and error handling; per-client blocks repeat with regular spacing, which is useful for abstraction but easy to misuse if hardcoded individually.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_ctrl_special_regs.h`
- Purpose: special/ECC/security/private register aperture for the VDEC control domain.
- Important symbols: `GLBL_PRIV_*`, `MEM_GW_*`, `MEM_ECC_*`, `GLBL_ERR_*`, `GLBL_SPARE_*`, and `GLBL_SEC_*`.
- Dependencies/integration: likely used for privileged RAS, memory-test, and security flows around the VDEC control block rather than normal decoding operations.
- Risks/study notes: names are intentionally generic; external documentation is required to know safe access sequences, especially for ECC control and error-clear paths.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_mme_ctrl_lo_regs.h`
- Purpose: low-level control register map for the DCORE1 MME controller.
- Important symbols: architectural status/command, sync-object address/value pairs, stream-select registers (`ARCH_A_SS`, `ARCH_B_SS`, `ARCH_COUT_SS`), QM stall/logging, EUS rollup controls, PCU rate-limit controls and dummy-data injection, protection/AGU/QM config, interrupts, EU rate-limit config, and debug words.
- Dependencies/integration: this is the local MMIO control plane for one matrix-math engine instance; it coordinates command execution, synchronization, and datapath throttling around the MME.
- Risks/study notes: command, interrupt-clear, and rate-limit registers are likely side-effectful; the presence of dummy-data and debug registers suggests bring-up/test hooks that production code should isolate carefully.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_sync_mngr_glbl_regs.h`
- Purpose: global sync-manager register map for DCORE1, centered on SOB/CQ/LBW coordination.
- Important symbols: SEI mask/cause, L2H compare/mask, ASID/security knobs, PI sizing, `CQ_BASE_ADDR_{L,H}_0..63`, `CQ_SIZE_LOG2_0..63`, `CQ_PI_0..63`, `CQ_SEC_0..63`, `LBW_ADDR_{L,H}_0..63`, `LBW_DATA_0..63`, and `CQ_INC_MODE_0..63`.
- Dependencies/integration: this block appears to provision many completion queues and low-bandwidth writeback channels for synchronization/completion signaling across the dcore.
- Risks/study notes: the repeated 64-entry arrays dominate the interface and strongly suggest table-driven software; split addresses and per-queue security/increment modes make off-by-one or slot-mismatch bugs likely.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore3_mme_ctrl_lo_regs.h`
- Purpose: low-level control register map for the DCORE3 MME controller.
- Important symbols: same schema as the DCORE1 MME controller: architectural status/command, sync-object programming, SS selectors, QM stall/logging, EUS/PCU throttling and dummy data, protection, interrupt handling, EU RL config, and debug registers.
- Dependencies/integration: per-dcore replicated control aperture for another MME instance, enabling software reuse across dcores with only base-address differences.
- Risks/study notes: the close mirror of `dcore1_mme_ctrl_lo_regs.h` makes abstraction attractive and manual duplication risky; any per-dcore behavioral difference is not visible in this header, so consumers should not infer one without other evidence.
