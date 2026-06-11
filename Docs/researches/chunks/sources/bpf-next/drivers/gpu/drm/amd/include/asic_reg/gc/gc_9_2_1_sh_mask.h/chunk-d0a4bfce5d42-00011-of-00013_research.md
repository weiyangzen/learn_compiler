## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield mask header for the GC 9.2.1 graphics block. It contains only preprocessor constants: `__SHIFT` and `_MASK` definitions for memory-mapped GPU register fields. The visible region covers mostly RLC, UTCL1/UTCL2, clock/power gating, semaphore/interrupt, and `gc_pwrdec` clock-gating control registers.

Important symbol groups:

- `RLC_SRM_*`: Save/restore memory control and command registers, including ARAM/DRAM address/data, GPM/RLCV command FIFO status, index-control address/data slots, busy status, and abort.
- `RLC_GPM_*`: GPM interrupt disable/force/status, general-purpose registers, and UTCL1 control for GPM threads 0-2.
- `RLC_SPM_UTCL1_*`, `RLC_GPM_UTCL1_TH*_ERROR_*`, `RLC_PREWALKER_UTCL1_*`: UTCL1 control, error capture, prewalker trigger/address/size, and busy/stall status fields.
- `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`: RLC-managed 3D clock gating / light sleep configuration, including enable bits, idle threshold, controller mode, sleep mode, ramp divider units, and delay counters.
- `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_SMU_CLK_REQ`: RLC-to-SMU command/argument/clock-request fields.
- `CGTS_*`: `gc_pwrdec` address block fields for shader/core clock-gating test/status/control. Repeated `CGTS_CU<N>_*_CTRL_REG` macros define per-compute-unit controls for SP, LDS, SQ, TA, SQC, TD, TCPF, and TCPI blocks.

Dependencies are purely textual C preprocessor dependencies. Consumers are expected to include this header alongside matching register-address headers and use these masks/shifts when composing or decoding 32-bit MMIO register values. There are no functions, structs, includes, or runtime logic in the visible chunk.

Integration role: this file is part of the AMD DRM register-definition layer. Driver code can write fields by shifting values according to `REGISTER__FIELD__SHIFT` and applying `REGISTER__FIELD_MASK`, or test status bits by masking register reads. The naming convention ties each field to a specific hardware register, which keeps low-level GPU setup, power management, interrupt handling, and diagnostics aligned with the ASIC register spec.

Risks and caveats:

- These constants are hardware ABI-like definitions; incorrect masks or shifts can cause bad MMIO programming, hangs, broken power management, or misleading diagnostics.
- Many fields are reserved. Driver code should preserve reserved bits unless hardware documentation explicitly says otherwise.
- Several repeated CU control definitions are nearly identical but not perfectly uniform: some TA/SQC registers include only `TA`, while others include both `TA` and `SQC`. Code should not assume every CU register has identical fields.
- The chunk starts and ends mid-file; guard macros, includes, earlier/later register groups, and complete trailing definitions are not visible here.

Study notes: read the macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For example, `RLC_PREWALKER_UTCL1_TRIG__VALID_MASK` is bit 0, `VMID_MASK` covers bits 1-4, permission bits are 6-8, and `READY_MASK` is bit 31. The `CGTS_CU*` region is highly patterned and useful for understanding how AMD exposes per-CU clock-gating overrides across shader sub-blocks.
