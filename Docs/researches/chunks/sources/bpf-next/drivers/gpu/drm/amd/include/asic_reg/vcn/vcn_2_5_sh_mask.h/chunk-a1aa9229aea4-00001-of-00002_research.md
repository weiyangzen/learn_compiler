## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`

Partial generated AMDGPU register bitfield header for VCN 2.5. It defines `*_SHIFT` and `*_MASK` constants for memory-mapped hardware registers, grouped by `addressBlock` comments. This chunk contains no functions or types, only preprocessor constants used by driver code to compose, extract, and validate register values.

Important areas visible here:

- `uvd0_mmsch_dec`: MMSCH microcode/SRAM access, scheduler control, interrupts, VF/VMID context, mailbox, GPUIOV command/status blocks, scratch registers, VFID FIFOs, and VM busy status.
- `uvd0_jpegnpdec`: JPEG decode control, ring buffer base/read/write/size fields, decode interrupts, pitch, GFX8/GFX10 tiling/address configuration, GPCOM command/data, and soft reset.
- `uvd0_uvd_jpeg_enc_dec` and `uvd0_uvd_jpeg_enc_sclk_dec`: JPEG encode interrupt/status/control, source buffer bases, pitch, tiling/address config, GPCOM, clock-gating, scratch, and soft reset.
- `uvd0_uvd_jrbc_dec` and `uvd0_uvd_jrbc_enc_dec`: JPEG ring buffer controller fields for decode and encode, including RB/IB pointers, sizes, condition-read timers, urgent priority, status/error bits, preemption commands, and fence data.
- `uvd0_uvd_jmi_dec`: JPEG memory interface control, VMID assignment, 64-bit BAR low/high address fields, swap controls, perf counters, preemption VMIDs, JPEG2 memory controls, and JMI reset/control.
- `uvd0_uvd_jpeg_common_*`: common JPEG interrupt aggregation, IH metadata routing, clock gating/status, memory light/deep/shutdown controls, soft reset, and perf-bank counters.
- `uvd0_uvd_pg_dec`: UVD/JPEG power-gating state/configuration, dynamic power-gating LMA access, pause/ack handshakes, scratch registers, page-fault status/clear bits, address config, and general-purpose counters.
- `uvd0_uvddec`: core UVD status, encoder pipe busy bits, soft reset/status, clock gating/status/control, SUVD clock gating, GPCOM VCPU/SYS command/data, VCPU/SYS interrupt enable/status/ack, master interrupt enable, job/context IDs, and ring buffer base/size/pointer registers. The chunk ends mid-definition at `UVD_RB_ARB_CTRL__RBC_DIS_MASK`.

Dependencies are implicit: consumers must include the companion register address header for actual register offsets and use AMDGPU register access helpers/macros elsewhere. These constants depend on exact VCN 2.5 hardware layout; they are not portable ABI definitions.

Integration role: this header is low-level hardware interface data for AMD DRM VCN initialization, ring setup, interrupt handling, power management, virtualization/SR-IOV, JPEG encode/decode, and command submission paths. The naming convention encodes `REGISTER__FIELD__SHIFT/MASK`, enabling reusable bit manipulation without hard-coded literals in driver logic.

Risks and gotchas:

- Bitfield mistakes are hardware-facing: a wrong mask/shift can corrupt register programming, break reset/power sequencing, misroute interrupts, or cause GPU hangs.
- Many fields are paired enable/status/ack variants with identical bit positions; mixing `_EN`, `_STATUS`, and `_ACK` symbols would compile but change behavior.
- Address and pointer masks commonly imply alignment, e.g. ring/base fields shifted by `0x4` or `0x6`; callers must preserve required alignment.
- Several names appear typo-preserved from generated specs, such as `FUNCTINO_ID`; renaming would break existing references.
- `L`-suffixed masks are C long constants. On normal kernel targets this is fine, but generated constants should still be treated as register-width values.
- This is a partial chunk, so the include guard close and remaining definitions are not visible.

Study notes: read this file as a hardware register schema, not hand-authored logic. Map a driver operation to register groups: ring setup uses `RB_BASE/RPTR/WPTR/SIZE`, interrupts use `*_INT_EN/STATUS/ACK`, reset uses `*_SOFT_RESET`, clock/power management uses `CGC_*` and `PGFSM/POWER_STATUS`, and virtualization uses `VMID`, `VF`, mailbox, and GPUIOV fields.
