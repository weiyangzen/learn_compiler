## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for GC 11.0.0. It defines `#define` constants mapping hardware register fields to bit shifts and masks. There is no executable logic here; its purpose is to let driver code compose, update, and decode MMIO register values without hard-coded bit positions.

Important visible register groups include:

- `GCEA_*`: error injection, GL2C/XBR credits and burst behavior, probe mapping/status, EDC counters, and SDP enablement.
- `RMI_*`: RMI control/status, UTCL1 interaction, xbar arbitration, scoreboard flush/invalidation status, clock control, GLX client ID mapping, spare/debug controls, and redundancy repair fields.
- `GCR_*` / `PMM_*`: PIO access and PMM flush/timer/interrupt status controls.
- `UTCL1_*`: UTCL1 bypass, forced invalidation, page-size configuration, allocation logging, and busy/status bits.
- `GCMC_VM_*`: framebuffer/system aperture, top-of-DRAM, local sysmem/FB ranges, VM steering, noalloc policy, and L1 TLB controls.
- `GCVM_L2_*` / `GCUTCL2_*`: VM L2 cache enablement, invalidation, parity, protection fault policy/status, identity aperture addresses, cache dump tooling, credit safety, and translation assist request/response fields.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: repeated per-context VM page-table and fault policy masks.
- `GCVM_INVALIDATE_ENG*`: repeated invalidate engine semaphores and request field layouts. The chunk ends mid-definition at `GCVM_INVALIDATE_ENG9_REQ__LOG_REQUEST_M`, so this source view is incomplete.

Dependencies are implicit C preprocessor consumers in AMDGPU driver code. These constants are meant to pair with register address headers and common bitfield helpers/macros elsewhere in the driver. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the right-shift amount, and `REGISTER__FIELD_MASK` gives the unshifted field mask.

Integration role: this file is ABI/binary-tooling-relevant because incorrect masks or shifts would program GPU hardware registers incorrectly. Driver initialization, VM fault handling, TLB/cache invalidation, clock gating, error handling, and diagnostic paths can all depend on these constants matching the ASIC register specification exactly.

Risks and study notes:

- Treat the file as generated hardware interface data, not handwritten logic. Manual edits are high risk unless synchronized with the authoritative register database.
- Many fields are repeated across contexts or invalidate engines; repetition is intentional and should not be refactored away inside this header.
- Several masks cover wide fields such as VMID/client-id bitmaps, aperture addresses, and fault interrupt enable maps; consumers must shift values before OR-ing and should mask inputs.
- Status/control fields can include write-one-to-clear or side-effect semantics, but this chunk only exposes masks/shifts, not access rules.
- The chunk begins and ends inside the file, so include guards, license text, earlier register groups, and later invalidate definitions are not visible here.
