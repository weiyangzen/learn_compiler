## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_masks.h`
Purpose: auto-generated bitfield metadata for the `PSOC_RESET_CONF` block. It describes how reset-control registers are packed, not where they live.

Important symbols/configuration: nearly every register exposes `*_SHIFT` and `*_MASK` pairs. The file is organized by reset cause (`PRSTN`, `SOFT`, `FW`, `WD`, `MNL`, `FLR`, `ECC_DERR`, `SW`) and by unit (`PSOC`, `CPU`, `ARC`, `SIF`, `TPC`, `NIC`, etc.). Mask widths encode unit fanout: single-bit units like `PSOC`/`CPU`/`PMMU`, wider masks for replicated engines like `TPC` (`0x1FFFFFF`), `NIC` (`0xFFF`), `VIDEO_DEC` (`0x3FF`), `PLL_L` (`0xFFFFFFFF`). `*_CLK_RST_CTRL` entries consistently expose `RST_SEL` in bits `0..7` and `CLK_DIS` at bit `16`.

Dependencies: meant to pair with `psoc_reset_conf_regs.h`; consumers need both the register address macros and these field masks. It also implicitly aligns with topology constants in `gaudi2.h` (engine counts).

Integration role: this is the low-level ABI for Gaudi2 reset sequencing, clock gating during reset, and unit-level reset broadcast. Driver code can compose writes without hardcoding bit widths.

Risks: auto-generated headers are easy to misuse if software assumes all reset enables are 1-bit; many are multi-bit vectors. Any generator/register-spec drift would silently corrupt reset targeting. Manual edits are explicitly forbidden.

Study notes: read this as a reset matrix. First block answers “which reset cause affects which units”; later `*_UNIT_RST` entries look like direct per-unit reset controls; final `*_CLK_RST_CTRL` entries are per-instance reset/clock selectors.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_regs.h`
Purpose: auto-generated MMIO address map for the `PSOC_RESET_CONF` register block.

Important symbols/configuration: `mmPSOC_RESET_CONF_*` macros enumerate the full block. The layout is highly regular: grouped reset-cause registers, then global indicators like `SOFT_RST`, `SW_ALL_RST`, `UNIT_RST_N`, then per-unit reset registers, then a long `*_CLK_RST_CTRL` array. Address spacing is mostly 4-byte increments, which suggests 32-bit registers.

Dependencies: field-level interpretation comes from `psoc_reset_conf_masks.h`. Counts of repeated registers line up with visible hardware replication elsewhere (`TPC_0..24`, `NIC_0..11`, `PLL_L_0..31`, etc.).

Integration role: this is the concrete address layer used by the Gaudi2 driver to program PSOC-mediated resets, global resets, per-unit resets, and per-instance clock/reset controls.

Risks: the address set is very large and index-heavy; off-by-one bugs are plausible if code derives register names from topology incorrectly. Since the file is generated, any hand-maintained code that duplicates offsets is a liability.

Study notes: useful landmarks are `0x4C74800` for global reset/status registers and `0x4C74B00+` for per-instance clock/reset control. Compare repeated instance ranges against `gaudi2.h` engine-count macros before writing loops.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_timestamp_regs.h`
Purpose: address map for the `PSOC_TIMESTAMP` block, likely an always-on or PSOC-local counter/timestamp peripheral.

Important symbols/configuration: core counter registers are `CNTCR`, `CNTSR`, `CNTCVL`, `CNTCVU`, and `CNTFID0`, followed by `PIDR*` and `CIDR*` identification registers. The split low/high counter value registers imply a 64-bit counter exposed as two 32-bit MMIO reads.

Dependencies: this file is standalone in the prompt; no matching masks header is provided here, so field decoding must come from other code or architecture knowledge not shown.

Integration role: gives firmware/driver code a fixed location for timestamp/counter reads, enable/status checks, and peripheral identification.

Risks: multiword counter reads are race-prone unless the caller uses a stable read sequence. Without masks in this subset, consumers must avoid guessing field encodings.

Study notes: `PIDR*`/`CIDR*` strongly resemble ARM-style peripheral ID blocks, so the driver may use this area both for timing and for hardware sanity checks.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_desc_regs.h`
Purpose: descriptor register map for rotator engine 0 (`ROT0_DESC`), covering job submission parameters.

Important symbols/configuration: registers span input/output image base addresses, geometry (`IN_IMG`, `OUT_IMG`, `STRIDE`, `STRIPE`, centers), trigonometric/transform coefficients (`SIN_D`, `COS_D`, `A0_M11`..`D2`), padding/background, completion messaging, mesh-warp support (`MESH_*`), buffering, CID offset, and final `PUSH_DESC`. Address pairs use `_L`/`_H` for 64-bit addresses.

Dependencies: likely programmed alongside `rot0_regs.h` and `rot0_masks.h` for engine control/status, and alongside `rot0_qm_*` for queue-manager driven submission.

Integration role: this is the per-job ABI for the rotator datapath. It exposes both simple rotation fields and a richer affine/mesh pipeline, suggesting the hardware handles more than fixed-angle rotation.

Risks: many related registers must be kept consistent across image dimensions, strides, stripe sizes, and transform coefficients; partial programming could produce bad DMA or corrupted output. No masks are provided here, so individual field packing inside composite registers is opaque in this subset.

Study notes: the presence of both legacy-looking angle terms and full matrix terms implies multiple operation modes. `PUSH_DESC` is the likely commit point; write ordering probably matters.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_masks.h`
Purpose: bitfield definitions for top-level rotator 0 control/status registers.

Important symbols/configuration: covers enable bits (`ROT0_KMD_MODE_EN`, completion queue enable), AXI/cache/protection controls, error handling (`ROT0_ERR_CFG`, `ROT0_ERR_STATUS`), outstanding/inflight counters for writeback and side buffers, MSS interrupt status/masks, clock gating, pad calculation disable, and mirror structures for `RSB` and `MRSB`. Several fields expose performance/debug counters and occupancy metrics.

Dependencies: pairs directly with `rot0_regs.h`; the descriptor-specific registers from `rot0_desc_regs.h` are separate. Some AXI-facing settings also relate conceptually to `rot0_qm_axuser_nonsecured_regs.h`.

Integration role: this header defines how software controls rotator runtime behavior around completion delivery, buffering, error policy, interrupt routing, and debug/monitoring.

Risks: error/status fields are bit-dense and span several functional domains (rotator HBW/LBW, QMAN). Misprogramming AXI cache/prot or rate-limiter fields could create subtle performance or coherency issues. `KMD_MODE` suggests privileged/driver-only behavior.

Study notes: the duplication between `RSB` and `MRSB` suggests separate side-buffer paths, likely normal and mesh-related. `MSS_SEI_*` and `MSS_SPI_*` indicate multiple interrupt classes reaching the engine wrapper.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_arc_aux_regs.h`
Purpose: massive address map for the rotator-0 queue manager’s ARC auxiliary block, covering ARC control, memory windows, interrupts, queueing, and bus overrides.

Important symbols/configuration: early registers handle ARC lifecycle (`RUN_HALT_REQ/ACK`, `RST_VEC_ADDR`, `ARC_RST*`, `WAKE_UP_EVENT`). Middle sections define address windows for SRAM/PCIe/CFG/HBM and general-purpose regions, per-context IDs and CID offsets, software interrupts, SEI/REI/ECC reporting, scratchpads, CBU/LBU AXI overrides, DCCM queue state (`BASE_ADDR`, `SIZE`, `PI`, `CI`, `PUSH_REG`, occupancy/valid-entry masks), and fork/region configuration for LBW/CBU/DCCM transactions.

Dependencies: tightly coupled with `rot0_qm_regs.h` and likely the ARC firmware running inside the QM complex. Engine-count style arrays here are internal to the ARC/QM block rather than global Gaudi2 topology.

Integration role: this is the firmware-facing control plane for the QM’s ARC microcontroller. It exposes queue state, address translation windows, debug/telemetry, and bus policy knobs that likely underpin command processing for rotator jobs.

Risks: this block mixes reset/control, MMIO windowing, and security-sensitive bus overrides. Wrong values can redirect traffic, disable protections, or break firmware-queue semantics. The sheer breadth of registers increases the chance of programming sequence bugs.

Study notes: group the file mentally into five areas: ARC run/reset, address-window setup, interrupt/error reporting, DCCM queue management, and bus/window override policy. The repeated `*_0..7` DCCM queue sets imply eight firmware-managed queues.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_axuser_nonsecured_regs.h`
Purpose: address map for non-secured AXUSER-related knobs of the rotator-0 QM.

Important symbols/configuration: registers configure HB attributes such as `ASID`, MMU bypass, strong ordering, no-snoop, write reduction, atomic-read behavior, QoS, core/e2e coordination, explicit read/write override low/high words, plus LB-side coordinate/lock/reserved/override registers.

Dependencies: complements `rot0_qm_regs.h` and the AXI/cache/prot fields in `rot0_masks.h`; this block is specifically about AXUSER sideband semantics rather than queue state.

Integration role: gives software a dedicated place to shape MMU, snoop, QoS, and ordering metadata for QM-generated AXI traffic in non-secured mode.

Risks: these bits affect memory ordering, coherence, and translation behavior. Misuse can cause performance regressions at best and data visibility/security issues at worst. Because there are override registers, accidental “force” configuration is a realistic hazard.

Study notes: the split between `HB_*` and `LB_*` suggests different sideband schemas for high-bandwidth and local-bus paths. The presence of `ASID` and `MMU_BP` is a strong hint this block participates in address-space tagging.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_cgm_regs.h`
Purpose: tiny address map for the rotator-0 QM clock-gating module (`QMAN_CGM`).

Important symbols/configuration: only three registers are exposed: `CFG`, `STS`, and `CFG1`.

Dependencies: likely consumed alongside `rot0_qm_regs.h` during power/performance tuning or bring-up. No masks are shown here, so field definitions live elsewhere.

Integration role: provides a minimal control/status surface for clock gating around the queue manager.

Risks: without masks in this subset, callers should not infer field layout. Incorrect CGM programming can stall the QM or defeat power saving.

Study notes: because the block is so small, it is probably a wrapper-level utility rather than part of the normal submission fast path.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_regs.h`
Purpose: full MMIO address map for rotator-0’s queue manager (`ROT0_QM`).

Important symbols/configuration: the file covers global config/error registers, four producer queues (`PQ_*_0..3`), five completion queues (`CQ_*_0..4`), completion message base addresses, fences/counters, command processor (`CP_*`) status and inputs, PQC buffers, arbitration (`ARB_*`) including weights and per-master credit state, ARC-specific CQ path, address overrides, engine/QM base addresses, SEI status/mask, error address/data capture, rate-limiter/perf counters, and indirect APB gateway registers.

Dependencies: structurally matches count macros in `gaudi2.h` (`NUM_OF_PQ_PER_QMAN = 4`, `NUM_OF_CQ_PER_QMAN = 5`, `NUM_OF_CP_PER_QMAN = 5`). It also integrates with `rot0_qm_arc_aux_regs.h`, `rot0_qm_axuser_nonsecured_regs.h`, and `rot0_qm_cgm_regs.h`.

Integration role: this is the submission/completion backbone for the rotator engine. It defines the host-visible queueing ABI, fence/barrier machinery, arbitration policy, CP execution state, and ARC interaction points.

Risks: queue indices and register families are repetitive; bugs in loop bounds or wrong queue-type assumptions are easy. Many registers are clearly runtime-critical, so bad programming could deadlock submission or corrupt completion handling. The indirect APB gateway adds another layer where addressing mistakes are costly.

Study notes: the file breaks down cleanly into global/Q state, CQ/CP state, PQC staging, arbitration, ARC CQ bridge, and perf/error handling. `gaudi2.h` is the best visible cross-check for queue counts.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_regs.h`
Purpose: top-level register address map for rotator 0 wrapper/control block.

Important symbols/configuration: addresses exist for KMD mode, completion queue setup, AXI behavior, error status, writeback controller (`WBC_*`), side buffers (`RSB_*`, `MRSB_*`), MSS halt/interrupt status/masks, padding control, QMAN config, clock enable, and final MSS status. This is the address companion to `rot0_masks.h`.

Dependencies: field decoding comes from `rot0_masks.h`; job-specific programming is in `rot0_desc_regs.h`; submission infrastructure is in `rot0_qm_regs.h`.

Integration role: software likely touches this block to enable the engine, configure completion/writeback behavior, inspect errors, and monitor wrapper-side buffers around the datapath.

Risks: wrapper controls sit near error/status logic, so accidental writes can change both datapath and observability. This block appears small but high-impact.

Study notes: if studying the rotator stack, start here plus `rot0_masks.h` for operational knobs, then move to `rot0_desc_regs.h` for per-job payload, then `rot0_qm_*` for queueing and firmware support.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_edge_0_regs.h`
Purpose: address map for one Gaudi2 crossbar instance, `XBAR_EDGE_0`.

Important symbols/configuration: repeated `LBW_*_BASE_ADDR` / `ADDR_MASK` and `DBG_*_BASE_ADDR` / `ADDR_MASK` pairs define routing windows for HIF, HMMU, EDMA, HBM, and XBAR destinations. Later registers configure EMEM bit locations, HIF channel placement, arbitration weights, MMU PC-index mapping, HBM user-response overrides, read/write rate limiters (`RL_RD_*`, `RL_WR_*`), end-to-end credits, upscale/down-conversion controls, and LFSR configuration.

Dependencies: structurally mirrored by `xbar_mid_0_regs.h`; engine counts in `gaudi2.h` explain some endpoint multiplicity, but this file itself is purely one-instance register mapping.

Integration role: this is the low-level routing and traffic-shaping surface for a crossbar slice. It likely determines how local-bus and debug accesses are decoded and how bandwidth/credit policies are enforced.

Risks: base/mask pairs are fundamental address-decoder settings; wrong programming can black-hole or misroute traffic. Separate LBW and DBG windows imply independent paths that must stay coherent in tooling/firmware.

Study notes: compare this file against `xbar_mid_0_regs.h` to identify which XBAR programming is templated across instances versus instance-specific only by base address.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_mid_0_regs.h`
Purpose: address map for another Gaudi2 crossbar instance, `XBAR_MID_0`.

Important symbols/configuration: the register set is effectively the same schema as `xbar_edge_0_regs.h`: LBW/DBG decode windows, internal address selectors, EMEM and HIF placement, MMU/HBM controls, rate limiting, credits, upscale/down-conversion, and LFSR-related registers.

Dependencies: same programming model as `xbar_edge_0_regs.h`; differing addresses imply a different XBAR tile/instance.

Integration role: provides the same routing/arbitration controls for the “mid” crossbar instance in the fabric topology.

Risks: because the shape is nearly identical to `XBAR_EDGE_0`, copy/paste programming bugs across instances are a concern. Instance confusion would be hard to detect from register names alone if code abstracts only by suffix.

Study notes: useful as evidence that Gaudi2 XBAR blocks share a common prototype. Any driver abstractions should probably be table-driven over base addresses rather than open-coded per instance.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2.h`
Purpose: hand-authored platform constants for Gaudi2 memory map, BAR layout, topology counts, and key sizing values.

Important symbols/configuration: defines BAR IDs/sizes, CFG/SRAM/flash physical regions, DRAM and host physical ranges, reserved VA ranges for ARC and virtual MSI-X doorbells, MSI-X count (`128`), queue entry size (`QMAN_PQ_ENTRY_SIZE = 16`), maximum ASIDs (`2`), ARC/DCCM sizing, and many engine-count macros (`NUM_OF_PQ_PER_QMAN = 4`, `NUM_OF_CQ_PER_QMAN = 5`, `NUM_OF_ROT = 2`, `NUM_OF_XBAR = 4`, `NIC_NUMBER_OF_MACROS = 12`, etc.).

Dependencies: these constants are the visible bridge between higher-level driver code and the generated register headers. Several generated files in this subset reflect these counts exactly.

Integration role: central static description of Gaudi2 topology and memory layout. Driver code can use it for MMIO/resource discovery, loop bounds, queue sizing, and address validation.

Risks: this file is foundational. Any mismatch between these counts and generated register ranges would cause structural bugs across the driver. Large literal addresses also require careful typing; the file correctly uses `ull` for many 64-bit constants.

Study notes: treat this as the authoritative human-readable summary of the ASIC shape. It is the best anchor for interpreting repeated register families elsewhere in the subset.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_events.h`
Purpose: auto-generated enumeration of Gaudi2 asynchronous event IDs.

Important symbols/configuration: `enum gaudi2_async_event_id` maps a very large event space to numeric IDs. Covered classes include PCIe faults/events, ECC single/double-bit errors for many engines, AXI error responses, PLL lock failures, MMU/security faults, BMON/SPMU signals, QM notifications, PSOC GPIO/system alerts, and rotator-specific events such as `GAUDI2_EVENT_ROTATOR0_SERR`, `..._DERR`, `..._AXI_ERROR_RESPONSE`, `..._BMON_SPMU`. `GAUDI2_EVENT_SIZE` terminates the namespace.

Dependencies: semantically depends on the hardware event fabric and on engine counts from `gaudi2.h`, but this file is self-contained as an ABI enum.

Integration role: gives firmware/driver/logging code stable symbolic names for asynchronous interrupt/event payloads. It is likely used in event decode paths, telemetry, and error handling.

Risks: the enum is sparse and huge; hardcoded assumptions about ranges or contiguous groups would be brittle. Because IDs are ABI-like, generator changes would have wide impact on logs, userspace interfaces, or firmware protocols.

Study notes: the file is easier to study by category than by number. The rotator/QM and TPC/MME/NIC sections also reveal how broadly Gaudi2 exposes per-engine fault telemetry.
