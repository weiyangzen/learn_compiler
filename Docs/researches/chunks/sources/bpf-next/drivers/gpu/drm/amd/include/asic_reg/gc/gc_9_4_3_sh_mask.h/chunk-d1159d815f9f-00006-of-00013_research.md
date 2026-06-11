## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GC 9.4.3 graphics block. It contains only C preprocessor constants: `*_SHIFT` values and corresponding `*_MASK` values for hardware registers. The visible portion spans cache/TCC/TCA/TCX controls, shader program resource registers, compute dispatch/resource registers, and command processor registers.

Important symbol groups:

- `TCC_*`, `TCA_*`, `TCX_*`: cache/client fabric control, DSM/error injection controls, foreground clock-gating disable bits, soft reset, writeback/invalidate status, and correctable/uncorrectable error status fields.
- `SPI_SHADER_*`: graphics shader stage programming fields for PS/VS/GS/HS/LS/ES, including program address low/high, resource registers, user data slots `0..31`, CU enable masks, wave limits, SGPR/VGPR counts, LDS sizing, trap/debug/IEEE/FP16 flags.
- `COMPUTE_*`: compute dispatch setup and execution state, including dimensions, starts/restarts, thread counts, program address, dispatch packet/scratch address, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, static CU masks per SE, temporary ring size, relaunch/wave restore, and user data slots.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor and ring-buffer programming fields: ring base/control/read/write pointers, doorbell ranges, interrupt enable/status bits, UTCL1 controls/errors, ECC/fatal error reporting, pipe/ring priorities, debug and power/memory-sleep controls.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code that already knows register addresses and uses these masks/shifts to compose or decode 32-bit MMIO register values. The chunk itself declares no functions, structs, includes, or compile-time conditionals.

Integration role: this file is ABI/binary-tooling relevant because constants encode the hardware register layout. Driver register writes, interrupt handling, shader dispatch setup, error reporting, and GPU initialization may depend on exact bit positions. The `addressBlock` comments mark visible register namespaces such as `xcd0_gc_shdec` and `xcd0_gc_cppdec`.

Risks:

- Any incorrect mask/shift pair can silently program the wrong hardware bitfield.
- Many fields are full-width `0xFFFFFFFFL`; users must still respect the intended register semantics.
- High-bit masks use `L` suffix, so type width/sign behavior can matter in expressions on unusual compilation targets.
- This chunk starts mid-definition and ends truncated at `CP_ME1_PIPE1_INT_CNTL__CP_E`, so the full file is required before drawing completeness conclusions.

Study notes: treat this as generated hardware metadata, not hand-authored logic. When reading AMDGPU code that uses these symbols, pair each `*_MASK` with its matching `*_SHIFT`; do not assume similar-looking graphics, compute, and ring registers have identical bit layouts, because several stage-specific resource registers place related fields at different offsets.
