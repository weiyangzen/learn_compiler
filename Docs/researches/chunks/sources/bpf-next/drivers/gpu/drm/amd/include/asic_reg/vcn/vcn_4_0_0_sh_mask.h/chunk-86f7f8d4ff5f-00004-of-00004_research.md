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
