# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h/chunk-86f7f8d4ff5f-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h/chunk-86f7f8d4ff5f-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h/chunk-86f7f8d4ff5f-00003-of-00004_research.md` |
| 4 | 786432-955544 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h/chunk-86f7f8d4ff5f-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-86f7f8d4ff5f-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

This chunk is the start of an AMDGPU VCN 4.0.0 register bitfield header. It defines preprocessor constants for register field shifts and masks, with the visible address block labeled `uvd0_uvddec`. There are no functions or data structures here; the file is a hardware register contract consumed by C code that performs MMIO/register read-modify-write operations.

Important symbols follow the generated pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Visible register groups include `UVD_TOP_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many `*_SUVD_CGC_GATE` variants, many `*_SUVD_CGC_GATE2` variants, and the beginning of `*_SUVD_CGC_CTRL` variants. The CGC naming indicates clock-gating configuration: gate bits, gate2 extension bits, and control/mode bits. Visible fields cover VCN/UVD blocks such as `SYS`, `UDEC`, `MPEG2`, `RBC`, `LMI_MC`, `VCPU`, `MMSCH`, plus SUVD/media sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `ENT`, `IME`, `EFC`, `SAOE`, `MPBE0/1`, `MPC1`, and codec-specific fields for `H264`, `HEVC`, `VP9`, and `AV1`.

The header has only an include guard, `_vcn_4_0_0_SH_MASK_HEADER`, and no visible `#include` dependencies. Its integration role is to provide symbolic bit positions and masks for other AMDGPU VCN 4.0.0 register-address headers or driver implementation files. These constants are ABI/binary-tooling relevant in the hardware sense: changing them changes which hardware bits driver code reads or writes.

Risks are mostly maintenance and correctness risks. The file appears generated and highly repetitive, so manual edits can easily introduce mismatched shift/mask pairs. Masks like `0x80000000L` touch the high bit and should be treated carefully in expressions involving signedness or type promotion. Since this is chunk 1 of 4 and ends mid-`SCM_SUVD_CGC_CTRL`, the full register surface and closing guard are not visible here.

Study notes: read each register group as a 32-bit bitfield map. Use `*_SHIFT` to position values and `*_MASK` to isolate or clear fields. The repeated SUVD groups share identical layouts across multiple hardware sub-block prefixes, while `GATE2` adds newer/extended blocks such as AV1, MPBE, CDEFE, and SIT_NXT fields.

### Chunk 2: `chunk-86f7f8d4ff5f-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.0 register bitfield mask/shift header. It defines C preprocessor constants for register fields: every register field generally has a `__SHIFT` value and a corresponding `__MASK` value, intended for constructing, extracting, or testing MMIO register values in AMDGPU VCN driver code.

Important symbol families visible here:

- `*_SUVD_CGC_CTRL`: repeated clock-gating control layouts for SUVD sub-blocks such as `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. These expose mode bits for subunits like `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `ENT`, `IME`, `SAOE`, `AVM`, `SIT_NXT_*`, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- `UVD_*_INT_EN`, `UVD_*_INT_STATUS`, `UVD_*_INT_ACK`: interrupt enable/status/ack bit layouts for VCPU, SYS, SUVD, encoder VCPU, and secondary interrupt registers. These include software ringbuffer interrupts, semaphore timeouts, page-fault reporting, firmware request/ack bits, AVM/MIF/MPRD events, and job start/done signaling.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: host/firmware command and message mailbox-style fields, with command send/source bits and 32-bit data payload masks.
- Ringbuffer and context fields: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered variants `2` through `4`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_RB_CNTL`, `UVD_RBC_*`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`. Alignment is encoded in masks/shifts, e.g. base-low fields start at bit `0x6`, size fields at bit `0x4`.
- Engine/control/reset fields: `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`, `UVD_JOB_START`, `UVD_JOB_DONE`.
- Clock/power/status fields: `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `UVD_FW_POWER_STATUS`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`.
- Address block markers visible in comments: `uvd0_ecpudec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_rbcdec`, and `uvd0_lmi_adpdec`. These divide register definitions by hardware block area.
- LMI address/register aperture fields: many `UVD_LMI_*_64BIT_BAR_LOW/HIGH` definitions expose low/high 32-bit halves of 64-bit base-address registers for RE, IT, MP, CM, DB, RBC, VCPU cache/noncache, MIF current/ref/BSP/BSD paths, privacy/imagepaste paths, and others.
- Performance/arbitration/cache configuration: `UVD_MPC_*` counters and controls, `UVD_LMI_ARB_CTRL2`, `UVD_ADP_ATOMIC_CONFIG`, VMID packing registers like `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` and `UVD_LMI_VCPU_NC_VMIDS_MULTI`, and latency counters such as `UVD_LMI_LAT_CTRL`, `UVD_LMI_LAT_CNTR`, `UVD_LMI_AVG_LAT_CNTR`.

Dependencies are implicit: this header provides constants only, with no functions, types, includes, or executable logic visible in the chunk. It is meant to be consumed by AMDGPU/DRM C source that performs register reads/writes, typically alongside address-definition headers for the same ASIC generation. The visible constants are ABI/binary-tooling relevant because they encode hardware register layouts exactly; changing a mask or shift changes the MMIO protocol used by the driver.

Integration role: this file is a low-level hardware contract layer for VCN 4.0.0. Higher-level driver code can use these macros to build register values without hard-coding bit positions. The repeated `*_EN`, `*_STATUS`, and `*_ACK` triplets suggest common interrupt handling flows: enable bits, read status, then write ack masks. The base/size/bar fields support ringbuffer setup, VCPU memory windows, firmware communication, cache/noncache regions, and LMI/MIF address routing.

Risks and gotchas:

- The chunk begins mid-file and ends mid-definition at `UVD_LMI_SPH__STS__SHIFT`, so include guards, license text, earlier register fields, and later masks are not visible.
- Many similarly named macros differ only by register prefix. Copy/paste mistakes between `EN`, `STATUS`, and `ACK`, or between VCPU/SYS/SUVD variants, would silently program the wrong bit.
- Some corresponding logical events occupy different bit positions across related registers, e.g. secondary VCPU interrupt status/ack/en fields do not all share identical shifts. Code should use the exact macro for the target register, not reuse another register’s bit number.
- Address and ringbuffer fields encode alignment by omitting low bits in masks. Callers must shift and mask consistently; writing raw byte addresses without respecting `*_SHIFT`/`*_MASK` can truncate or misalign hardware pointers.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be handled with unsigned-width care in C expressions to avoid sign-extension or type surprises on unusual build paths.

Study notes: treat this header as data, not logic. The useful way to read it is by hardware subsystem: clock gating, interrupts, firmware mailbox, ringbuffers, reset/control, status/power, VCPU cache windows, MPC decode, RBC command processor, and LMI address apertures. For driver debugging, these macros identify which bit in a register corresponds to a failed interrupt, stuck busy bit, reset status, firmware mailbox state, or incorrectly programmed memory aperture.

### Chunk 3: `chunk-86f7f8d4ff5f-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

Partial generated-style AMD VCN 4.0.0 register bitfield header. This chunk defines `*_SHIFT` and `*_MASK` constants for hardware register fields, not executable logic. It is ABI/binary-tooling relevant because these constants encode MMIO register layouts used to program and inspect the VCN/UVD video, JPEG, memory-interface, power, virtualization, and scheduler blocks.

Important visible groups include:

- LMI/UVD memory interface controls: `UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_STATUS`, urgent controls, coherency bits, cache VMIDs, BAR high/low address fields, swap controls, MC credit fields, perf counters.
- JPEG decode/register block: `UVD_JPEG_CNTL`, ring-buffer base/read/write pointers, decode counters, SPS/image dimensions, interrupt enable/status bits, tier controls, output buffer controls, tiling/address config for GFX8/GFX10, soft reset.
- JPEG ring-buffer controller: `UVD_JRBC_*` fields for RB/IB pointers, sizes, status, condition-read timers, illegal-command and timeout status, preemption fence command/data.
- JMI/JPEG memory interface: urgent/QoS controls, page-fault controls, burst/swap/drop/clamping, per-client VMIDs, many 64-bit BAR low/high address registers, clean status, latency/perf counters, atomic controls, RAS controls.
- JPEG common and clock-gating: system interrupt enable/status/ack, memcheck interrupt enable/status/ack, master interrupt control, IH metadata fields, arbitration drops, `JPEG_CGC_*`, memory light/deep/shutdown controls, perf-bank counters.
- Power/feature/runtime state: `UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, DPG LMA controls, scratch registers, page-fault status/clear bits, clock down-spread controls, timestamp counters, `VCN_FEATURES`, RAS poison status, version fields, doorbell controls, RB enable/write-pointer controls.
- MMSCH scheduler/virtualization: microcode/SRAM address/data, VF context/GPCOM address and mailbox fields, interrupts, timeout/idle bits, non-cache windows, GPU IOV command/status/context blocks, VFID FIFO pointers, VM busy status.
- The chunk ends mid-definition in `uvd0_slmi_adpdec`, so that address block is incomplete here.

Dependencies are only C preprocessor consumers. The naming convention is consistent: register name, field name, then `__SHIFT` or `__MASK`; field extraction/set code is expected to combine these constants with register read/write helpers elsewhere. The constants use `L`-suffixed 32-bit masks, so consumers should avoid signed-width surprises when shifting or comparing high-bit masks such as `0x80000000L`.

Risks and notable quirks visible in this chunk:

- This is likely generated hardware-description material; manual edits are high risk because a single mask/shift mismatch can silently misprogram hardware.
- `UVD_PGFSM_STATUS` block appears to contain `#define UVD_PGFSM_CONFIG__UVDNB_PWR_CONFIG_MASK 0x30000000L` inside the status section, which looks like a naming/placement anomaly visible in the source.
- Several MMSCH GPU IOV fields use `FUNCTINO_ID` / `NEXT_FUNCTINO_ID`, likely preserving a hardware/spec spelling typo; downstream code must use the exact symbol names.
- Many paired 64-bit BAR registers split low/high 32-bit halves. Programming order, alignment, and VMID selection matter, but exact sequencing is not visible in this chunk.
- Interrupt/status/ack registers often share identical bit layouts; confusing enable/status/ack masks would produce missed or stuck interrupts.
- Ring-buffer pointer masks generally start at shift `0x4`, implying 16-byte granularity. Raw pointer values must be aligned before masking.
- Memcheck clamping/drop controls and page-fault clear/status fields are security/stability sensitive because they govern out-of-range memory behavior.

Study notes: read this as a register map, not a normal API. Group symbols by address block comments first, then by data path: command rings, JPEG decode/encode, memory interface, power gating, virtualization, interrupts/RAS. For any driver change, verify the paired register address header and the call site using these masks; this file alone gives field layout but not reset values, legal enum values, or required programming sequences.

### Chunk 4: `chunk-86f7f8d4ff5f-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask header for VCN 4.0.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, update, and decode memory-mapped hardware register values without hard-coded bit arithmetic.

Important symbol groups visible here:

- `UVD_LMI_MMSCH_*`: MMSCH LMI BAR low/high fields, VMID packing for 8 non-cacheable clients, MMSCH coherency/VM/drop/read/write controls, MMSCH LMI clean status, and RAS control bits.
- `UVD_CGC_*`: clock/memory gating controls for VCN subblocks, including light sleep, deep sleep, shutdown, dynamic clock ramps, delay fields, and status.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`: full 32-bit software scratch register data fields.
- `UVD_IH_SEM_CTRL` and `VCN_UMSCH_IH_*`: interrupt handler/semaphore control fields such as stall, status clean, VMID, user data, ring ID, and context ID.
- `UVD_LMI_CRC*`, `UVD_LMI_SWAP_CNTL2`: CRC and memory-controller byte-swap configuration.
- `UVD_MEMCHECK*_SYS_*` and `UVD_MEMCHECK*_VCPU_*`: interrupt enable/status/ack bitfields for memory-check errors, split across primary and secondary status/ack registers and mirrored for system vs VCPU paths.
- `VCN_UMSCH_*`: user-mode scheduler/MES control registers: UTCL1 behavior, busy status, ring buffer base/size/read/write pointers, master interrupt enable, interrupt source/status/ack, clock gating, debug, force, reset, and internal register violation reporting.
- `VCN_MES_*`: MES micro-engine control/status/configuration fields, including program counter/interrupt/vector registers, RISC-V-like machine CSRs (`MSTATUS`, `MEPC`, `MCAUSE`, `MTIME`, `MISA`, etc.), cache ops, pipe priority/reset/active flags, scratch data, local aperture/base/mask windows, DC/IC bases, and 16 DC apertures.
- `VCN_HYP_ME1_PIPE*_VMID_CNTL`: hypervisor pipe VMID allow-mask/default configuration.

Dependencies are implicit: this header has no functions, types, or includes in the visible chunk. It depends on C preprocessor consumption by AMDGPU driver code and on matching register address definitions elsewhere, likely companion `*_offset.h`/`*_d.h` headers. The constants are ABI-like hardware interface data: changing a mask or shift changes how the kernel programs the GPU.

Integration role: driver implementation files can use these macros with register read/modify/write helpers to avoid open-coded bit positions. The repeated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention supports mechanical use by shared AMD register helper macros.

Risks and gotchas:

- This is hardware-spec data, not logic; typos are high impact and hard to catch with normal unit tests.
- Several similarly named fields differ by register family, especially `SYS` vs `VCPU` memcheck layouts and `MEMCHECK2` bit positions. Copying masks across groups would be unsafe.
- Some fields expose alignment requirements through low-bit-zero masks, e.g. `VCN_UMSCH_RB_BASE_LO` starts at bit 6, `VCN_MES_IC_BASE_LO` at bit 12, and MES local/DC bases at bit 16.
- `VCN_MES_DC_OP_CNTL` contains both `DEPRECATED` and misspelled `DEPRACATED`; consumers may need to preserve exact generated names.
- Full-width masks use `0xFFFFFFFFL`; code should ensure register values are treated as 32-bit where relevant despite C `long` width varying by architecture.

Study notes: read this file as a register-field dictionary. Pair each mask with its shift, and cross-check against the corresponding register offset header before looking for runtime behavior. The most behaviorally important areas in this chunk are scheduler/MES setup, interrupt routing/acknowledgement, cache invalidation, VMID/aperture programming, clock gating, and memory-check error reporting.
