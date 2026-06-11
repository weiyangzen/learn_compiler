## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register field header. It defines `#define` constants for bit shifts and masks used to pack, unpack, and update MMHUB 3.0.2 hardware registers. The visible content is purely preprocessor metadata: no functions, types, includes, or executable logic appear in this chunk.

Important symbol families visible here:

- `DAGB1_*`: register fields for DAGB read clients, bandwidth control, virtual-channel mapping, credits, pending/busy state, FIFOs, performance counters, SDP arbitration, error status, and clock-gating controls.
- `DAGB0_SDP_*`: tail of DAGB0 SDP fatal/status and latency/clock control fields.
- `PCTL_*`: MMHUB power/control fields, deep sleep controls, slice configuration, register-engine execution/RAM access, register-save ranges, status, reserved fields, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and L1 performance-counter configuration/result fields.
- `MMVM_L2_*`: L2 VM/TLB/cache controls, invalidate controls, protection fault controls/status/address registers, dummy page fault fields, and identity aperture/physical offset fields.

The dominant convention is paired `__SHIFT` and `__MASK` macros, for example `DAGB1_RDCLI0__VIRT_CHAN__SHIFT` with `DAGB1_RDCLI0__VIRT_CHAN_MASK`. Consumers are expected to use these with register read-modify-write helpers elsewhere in the AMDGPU driver. Masks are 32-bit constants with an `L` suffix, so callers need to be careful with integer promotion and register-width assumptions.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code, debug tooling, register dumps, power management paths, MMU/TLB handling, and performance counter setup can all depend on exact bit positions. The visible `addressBlock` comments group fields by hardware block, such as `mmhub_pctldec`, `mmhub_l1tlb_mmvml1pfdec`, `mmhub_l1tlb_mmvml1pldec`, `mmhub_l1tlb_mmvml1prdec`, and `mmhub_mmutcl2_mmvml2pfdec`.

Dependencies are implicit rather than textual: this header depends on matching register-address definitions elsewhere, likely a companion offset header, and on AMDGPU register access macros that know how to apply these masks/shifts. The chunk itself introduces no include dependencies.

Risks:

- The chunk begins and ends mid-file; the first visible token appears truncated (`SK 0x00000040L`), and the final `MMVM_L2_CNTL4__MM_NONRT_IFIFO_ACTIVE_TRANSACTION_LIMIT__SHIFT` line is incomplete in the prompt.
- Any incorrect mask or shift would silently program the wrong hardware bits.
- Repeated register templates such as `DAGB1_RDCLI0` through `DAGB1_RDCLI23`, `DAGB1_RD_VC0_CNTL` through `VC5`, and slice-specific `PCTL_SLICE0/1_*` blocks are easy to copy-edit incorrectly.
- Some fields are control-sensitive: cache/TLB invalidation, protection fault handling, crash-on-fault bits, parity/error handling, clock gating, deep sleep, and register-engine execution can affect stability or fault recovery.

Study notes: read this as a hardware register schema, not as handwritten business logic. The key is to map each register group to its subsystem: DAGB for data/address gateway behavior and arbitration, SDP for system data path credits/errors/arbitration, PCTL for power and register-engine state, L1/L2 VM blocks for TLB/cache/fault behavior. When tracing usage, search for the base register names without `__SHIFT`/`_MASK`, then inspect how callers combine these constants in register writes.
