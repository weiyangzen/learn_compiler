# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h/chunk-9eb4cd465b7d-00001-of-00002_research.md` |
| 2 | 262144-464992 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h/chunk-9eb4cd465b7d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9eb4cd465b7d-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`

**Purpose:** Hardware register field definition header for AMD VCN 2.6.0. This chunk defines C preprocessor macros for register bit shifts and masks, grouped by `addressBlock` comments. It contains no executable logic, types, includes, or helper functions; it is a raw hardware ABI description used by driver code to pack, mask, read, and write MMIO register fields.

**Important symbols/configuration:** The file uses a consistent macro shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible register groups cover VCPU cache/non-cache setup, JPEG decode/encode control, LMI/JMI memory interface controls, MMSCH scheduler state, interrupt/status/ack registers, VMID routing, RAS controls, clock-gating controls, soft reset controls, ring-buffer/IB controls, performance counters, tiling/address-mode configuration, and many 64-bit BAR low/high address registers.

Notable blocks in this chunk:

- `uvd0_ecpudec`: VCPU cache offsets/sizes, non-cache regions, VCPU control/reset/trace/indirect access.
- `uvd0_jpegnpdec`: JPEG decode ring buffer, picture info, interrupt enables/status, tiling/address config, output buffer, soft reset.
- `uvd0_lmi_adpdec`: many 64-bit BAR low/high pairs, VMID selectors, coherency/swap/urgent/latency/perfmon controls, LMI status.
- `uvd0_mmsch_dec`: MMSCH microcode/SRAM access, VF mailbox/context registers, interrupts, GPU IOV scheduling blocks, VM busy status.
- `uvd0_uvd_jmi_dec`: JPEG/JRBC memory interface urgency, clamping, VMID routing, swap controls, atomics, clean status, decode/encode BARs.
- `uvd0_uvd_jpeg_common_dec` and `...sclk_dec`: JPEG shared interrupt, reset, clock gating, memory power-state, and perf counter fields.
- `uvd0_uvd_jpeg_enc_dec` and `...enc_sclk_dec`: JPEG encoder interrupts, engine control, source format/size, pitch/base addresses, table controls, tiling/address mode.
- `uvd0_uvd_jrbc_dec`: JRBC ring/IB pointers, urgent controls, conditional read timer, reset/status; chunk cuts off during `UVD_JRBC_IB_BUF_STATUS`.

**Dependencies:** This header has only an include guard and macro definitions. It depends implicitly on consumers using these names with corresponding register offset definitions, but those offsets and access helpers are not visible in this chunk. The `L` suffix on masks means the constants are C `long` literals.

**Integration role:** The file is a low-level contract between AMDGPU VCN driver code and the VCN 2.6.0 hardware register layout. Consumers likely combine masks and shifts when composing register values, testing status bits, programming BAR addresses, configuring VMIDs, resetting blocks, enabling interrupts, and controlling JPEG decode/encode paths.

**Risks:** Any incorrect mask/shift silently programs the wrong hardware bits, so this file is high impact despite being “just defines.” Several fields are hardware-control sensitive: reset bits, clock gating, memory coherency, VMID routing, BAR addresses, interrupt enables, urgent/stall controls, and memcheck clamping. Generated naming quirks such as `FUNCTINO_ID` and lowercase `atomic_*` fields must be preserved for compatibility with existing consumers. The chunk is partial and ends mid-register, so conclusions about the full JRBC block or include guard closure cannot be made from this view.

**Study notes:** Treat this as generated register metadata, not hand-authored driver logic. Read it by address block, then by subsystem: VCPU setup, JPEG decode/encode engines, memory interfaces, scheduler/virtualization, interrupts/RAS, and clock/reset/perf controls. When studying call sites, search for full register names rather than field names alone, because common field names like `DATA`, `BITS_31_0`, `VMID`, `SOFT_RESET`, and `COUNT` repeat heavily.

### Chunk 2: `chunk-9eb4cd465b7d-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`

This chunk is the latter portion of an AMDGPU generated register bitfield header for VCN 2.6.0. It defines `#define` constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only C preprocessor metadata, not executable logic.

Important visible register groups include JPEG ring-buffer controller fields, encoder JRBC fields, MPC decoder cache/control fields, UVD power-gating and dynamic power-gating fields, RBC decode ring/semaphore controls, UVD top-level decode/interrupt/clock-gating controls, ring buffer base/size/pointer registers, context/scratch registers, and MPEG2/DXVA-related fields.

Key symbol families:
- `UVD_JRBC_*` and `UVD_JRBC_ENC_*`: JPEG decode/encode ring buffer and indirect buffer status, write/read pointers, sizes, preemption commands, fence data, soft reset, status, and timeout controls.
- `UVD_MPC_*`: motion/picture cache counters, pitch, replacement/urgent/test modes, mux/ALU selection, performance counters, and indirect index/data access.
- `UVD_PGFSM_*`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_DPG_*`: power-gating state/configuration, snoop disable bits, DPG pause, local memory access controls, cache BAR/VMID fields, and page-fault status.
- `UVD_RBC_*`, `UVD_SEMA_*`, `UVD_ENGINE_CNTL`: decode ring-buffer controller configuration, write-pointer polling, swap controls, VCPU access, semaphore command/address/timeout controls, and engine start.
- `UVD_STATUS`, `UVD_SOFT_RESET*`, `UVD_CGC_*`, `UVD_SUVD_CGC_*`: top-level busy/status bits, soft reset bits for many subblocks, clock-gating gate/status/control masks, and scalable UVD clock-gating fields.
- `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`: interrupt enable/status/ack/route definitions for VCPU, system, SUVD, encoder VCPU, and master interrupt aggregation.
- `UVD_RB_*`, `UVD_OUT_RB_*`: multiple ring buffer base low/high, size, read pointer, and write pointer fields.
- `UVD_GP_SCRATCH*`, `UVD_SCRATCH*`: full-width scratch register data fields.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: firmware/system command and mailbox-style communication fields.
- `UVD_VERSION`, `UVD_FW_VERSION`: version reporting bitfields.

Dependencies are implicit: this header is intended to be included by AMDGPU driver code that already knows the corresponding register addresses, likely from a paired offset header. The constants depend on C preprocessor semantics and fixed-width MMIO register conventions. There are no includes or type dependencies visible in this chunk.

Integration role: these masks and shifts are used by driver code to compose, extract, poll, acknowledge, and clear hardware register fields safely. The file separates symbolic register field layout from operational code, making ASIC-specific VCN programming code readable and reducing hard-coded bit arithmetic in the driver.

Risks and caveats:
- This is a partial chunk; earlier definitions, include guards, register address constants, and paired headers are not visible.
- The first visible line appears truncated: `VD_JRBC_IB_BUF_STATUS__IB_BUF_VALID__SHIFT 0x0` lacks the visible `#define` prefix and leading `U`, suggesting the chunk begins mid-line or after a cut boundary.
- Values are hardware ABI: changing any mask or shift can silently break MMIO programming, interrupts, reset sequencing, power management, or ring buffer operation.
- Many fields are write-one/ack/clear style by naming convention, but the chunk does not document access semantics. Callers must rely on hardware docs or surrounding driver code.
- Several masks use `L` suffixes and full 32-bit high bits such as `0x80000000L`; consumers should avoid signedness assumptions in expressions.

Study notes:
- Read this as generated register metadata, not policy logic.
- Pair every `*_MASK` with its matching `*_SHIFT`; common usage is `(value << SHIFT) & MASK` or `(reg & MASK) >> SHIFT`.
- Address-block comments are useful navigation markers: `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_pg_dec`, `uvd0_uvd_rbcdec`, and `uvd0_uvddec`.
- The most operationally sensitive areas are ring-buffer pointer/size/base fields, interrupt status/ack fields, soft reset bits, clock/power-gating controls, semaphore timeout fields, and page-fault status/clear bits.
