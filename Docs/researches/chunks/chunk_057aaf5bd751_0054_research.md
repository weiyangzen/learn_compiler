# Chunk Research: chunk_057aaf5bd751_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 131466-133888

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header slice. It contains only C preprocessor constants for hardware register bit fields: each field is represented by a `__SHIFT` macro and a `_MASK` macro. There are no functions, structs, enums, variables, branches, loops, or direct MMIO operations in this range.

The slice spans 2,423 source lines and contains 2,029 `#define` lines: 1,012 `__SHIFT` definitions and 1,017 `_MASK` definitions. The mismatch is because the chunk starts inside the tail of `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`, where only the final five mask definitions are visible. It then covers complete repeated BIF/PFVF register-mask blocks for virtual functions VF5 through VF15 and finishes with the complete `syshub_mmreg_ind_syshubind` block before the file-level `#endif`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU NBIO code and generated register helpers:

- `BIF_BX_DEV0_EPF0_VF<n>_<register>__<field>__SHIFT` gives the low bit position of a VF-specific BIF field.
- `BIF_BX_DEV0_EPF0_VF<n>_<register>__<field>_MASK` gives the raw bit mask for that VF-specific field.
- `SYSHUB_MMREG_IND_<register>__<field>__SHIFT` and `_MASK` provide equivalent masks for SYSHUB indirect MMREG fields.
- `// addressBlock:` and `//<register>` comments group following constants by generated hardware block and register, but do not emit symbols.

The VF5-VF15 blocks each expose the same register shape:

- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for VF MMIO index/data aperture selection.
- `BIF_BME_STATUS` for DMA-on-BME-low detection and clear.
- `BIF_ATOMIC_ERR_LOG` for unsupported/invalid atomic request error bits and corresponding clear bits.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `DOORBELL_SELFRING_GPA_APER_BASE_LOW`, and `DOORBELL_SELFRING_GPA_APER_CNTL` for per-VF doorbell GPA aperture base, enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL` and `HDP_MEM_COHERENCY_FLUSH_CNTL` for one-bit HDP coherency flush address controls.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` with per-client bits for `CP0` through `CP9`, `SDMA0`, and `SDMA1`.
- `BIF_TRANS_PENDING` for master/slave transaction-pending status.
- Four transmit and four receive mailbox message-buffer data words.
- `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX` for valid/ack handshakes, interrupt enables, 4-bit transmit/receive message payload fields, and VM/HV mailbox status.

The SYSHUB indirect block exposes masks for:

- Deep-sleep control on `SOCCLK` and `SHUBCLK`: `SYSHUB_DS_CTRL_*`, `DS_CTRL2_*`, and BGEN enhancement bypass/immediate enable controls.
- DMA QoS and class controls for clock domains `CLK0` and `CLK1`: `*_SYSHUB_QOS_CNTL` and repeated `DMA_CLK*_SW*_CL*_CNTL` masks for reset behavior, static QoS override, and read/write WRR weights.
- Host clock class reset controls under `HST_CLK0_SW*_CL*_CNTL`.
- SYSHUB clock-gating and idle/status controls: `SYSHUB_CG_CNTL`, `SYSHUB_TRANS_IDLE`, `SYSHUB_HP_TIMER`, `SYSHUB_MGCG_CTRL_SOCCLK`, `SYSHUB_MGCG_CTRL_SHUBCLK`, `SYSHUB_SCRATCH`, and `SYSHUB_CL_MASK`.
- NIC-400 function-modification masks for ASIB/AMIB interfaces, primarily `read_iss_override` and `write_iss_override` bits.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time substitution when a translation unit includes this header and combines these constants with register addresses and read/modify/write helpers.

The generated layout is regular:

1. An address-block comment names a hardware address block.
2. A register comment names the register.
3. Field `__SHIFT` constants appear in bit-position order.
4. Corresponding `_MASK` constants appear in the same field order.

Driver-side control flow is outside this chunk. In practice, users of these masks may perform VF mailbox handshakes, clear BME/atomic error logs, program doorbell apertures, request HDP flushes and poll flush-done bits, inspect transaction-pending state, or tune SYSHUB QoS/clock-gating behavior.

## State And Data Semantics

This chunk defines no in-memory state. The represented state is hardware state in NBIO BIF/PFVF and SYSHUB indirect registers.

Important state domains visible in the field names include:

- SR-IOV or virtualization-facing VF state for VF5-VF15. The macro names are per-VF copies, so callers must choose the VF-specific register address and mask pair consistently.
- Mailbox protocol state split across data buffers, valid bits, acknowledge bits, interrupt-enable bits, and compact VM/HV message payload fields. The register layout suggests explicit producer/consumer handshakes but does not define ordering rules.
- Doorbell aperture state for guest physical address windows: high/low base registers, enable, mode, and size fields.
- Error and status state: BME-low DMA detection, atomic request error reasons, master/slave transaction-pending bits, and HDP flush request/done client bits.
- SYSHUB deep-sleep, dynamic clocking, clock gating, QoS override, WRR arbitration, transaction idle, scratch, class-mask, and NIC-400 issuing override state.

Several registers pair state bits with clear or override bits. For example, BME and atomic error logs include `CLEAR_*` fields, while SYSHUB QoS and clocking blocks expose override-enable fields next to override-value fields. Correct consumers need the hardware access semantics for whether a field is status, sticky status, write-one-to-clear, self-clearing control, or normal writable configuration.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become meaningful when combined with:

- Matching NBIO 6.1 register address definitions from neighboring generated ASIC register headers, commonly using `reg*`, `mm*`, `ix*`, or similar address macros.
- AMDGPU register access helpers such as SOC15/NBIO MMIO and indirect MMREG read/write paths.
- Runtime code that selects a VF, mailbox endpoint, HDP client, or SYSHUB indirect register and applies these masks to register values.
- Hardware documentation or generated metadata that supplies reset values, access permissions, side effects, and legal sequencing.

The SYSHUB masks are likely paired with SYSHUB indirect read/write helpers rather than ordinary direct MMIO helpers. Similar AMDGPU code for later NBIO generations accesses `SYSHUB_MMREG_IND_*` registers through `nbio_*_read_syshub_ind_mmr()` and `nbio_*_write_syshub_ind_mmr()` style helpers, but the exact NBIO 6.1 call sites are outside this chunk.

## Risks

- The line range begins in the middle of `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`; the visible VF4 content is only the final five `_MASK` constants, with the register comment and `__SHIFT` constants located before this chunk.
- The repeated VF5-VF15 macro names compile even if a caller mixes a mask from one VF with another VF's address macro. That kind of lane/VF mismatch is not type-checked.
- Mailbox valid/ack/interrupt bits are protocol-sensitive. Setting valid, ack, or interrupt-enable fields out of sequence can lose messages, leave an endpoint waiting, or raise unexpected interrupts.
- Doorbell aperture programming is security-sensitive in virtualized systems. Incorrect base, size, mode, or enable values can expose the wrong guest physical range or break guest doorbell delivery.
- HDP flush request/done bits are client-indexed. Polling the wrong done bit or failing to wait for completion can create coherency bugs between CPU-visible memory and GPU engines.
- Clear bits in BME and atomic error registers sit beside status bits. Read/modify/write code must avoid accidentally clearing diagnostic state while trying to inspect it.
- SYSHUB QoS, WRR weights, deep-sleep, MGCG, and NIC-400 issuing overrides can affect system fabric performance and power behavior. Incorrect programming may cause latency spikes, deadlocks, missed idle detection, or power-management regressions.
- Reserved or undocumented behavior is not represented here. The masks expose bit positions but do not say which fields are safe to write on all NBIO 6.1 ASICs.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX` starts before line 131466, including its register marker and shift definitions.
- Earlier chunks likely define equivalent VF0-VF4 BIF/PFVF blocks. Those are needed to confirm whether VF5-VF15 are exact generated repeats or have any earlier-block exceptions.
- Register address macros for all `BIF_BX_DEV0_EPF0_VF*` and `SYSHUB_MMREG_IND_*` registers are outside this slice, so this report cannot map masks/shifts to MMIO offsets.
- Runtime call sites and sequencing are outside this chunk. Mailbox handshakes, HDP flush polling, doorbell aperture setup, error clearing, and SYSHUB power/QoS programming need to be resolved in AMDGPU NBIO code and hardware documentation.
- Reset values, access modes, sticky/clear semantics, privilege requirements, and ASIC-specific errata are not included in this generated mask header.
