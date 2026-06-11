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
