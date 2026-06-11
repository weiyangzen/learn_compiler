## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GMC 6.0 block. It defines `_MASK` and `__SHIFT` constants used by C driver code to pack, unpack, set, clear, and test hardware register fields without hard-coded bit arithmetic at call sites. The visible content is preprocessor-only: no functions, structs, or executable logic.

Important symbol groups visible here:

- `MC_SEQ_*`: memory-controller sequencer training, wakeup, timing, write-control, TSM debug, TX framing, EDC/DBI/WCDR/FCK fields.
- `MC_SHARED_*`: channel mapping/remapping and blackout control fields.
- `MC_TRAIN_*`: training status and PRBS error fields for DQ, DBI, EDC, WCK, address/control signals.
- `MC_VM_*` and `VM_*`: GPU virtual-memory aperture, page-table, context, TLB, L2 cache, invalidate, fault reporting, and PRT fields.
- `MC_WR_*`: write-client arbitration/throttling groups for CB, DB, hub, TC, graphics, system, and other clients.
- `MC_XBAR_*`: memory crossbar arbitration, channel remap, credits, remote routing, performance monitor, and spare/debug fields.
- `MC_XPB_*`: XPB routing, peer/P2P BAR setup, cache-line grouping config, flush mapping, pipe/interface status, clock gating, sub-block reset/stall controls.
- `MPLL_*`: memory PLL control, status, spread-spectrum, lock/reset timing, microcode instruction fields, and per-DQ PLL power/reset/status fields.

Dependencies are implicit: this header is intended to be included by AMDGPU/DRM source that also knows the corresponding register addresses, likely from a paired register-offset header. These macros only describe bit layout; they do not perform MMIO access or define register addresses in the visible chunk.

Integration role: callers combine these constants with read/modify/write helpers, for example by masking a register value with `FOO__BAR_MASK` and shifting by `FOO__BAR__SHIFT`. The naming convention encodes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, which is important for automated use by AMD register helper macros.

Risks and pitfalls:

- This is hardware ABI surface: changing any mask or shift can silently corrupt register programming.
- The chunk begins mid-definition (`AKEUP_MASK...`), so the first visible line is incomplete context and should not be treated as a valid standalone symbol name.
- Many fields repeat across instances, such as `D0`/`D1`, VM contexts, XPB BARs, and route maps. Copy/paste edits are high risk because nearby constants differ only by small suffixes.
- Several masks cover full 32-bit values (`0xffffffffL`), while others use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations.
- Some field names include reserved/spare/debug/test controls. Driver code should avoid modifying those unless the relevant programming sequence requires it.

Study notes: read this file as register metadata, not business logic. The useful learning path is to pair these masks with the driver code that writes GMC 6.0 registers, then trace how VM setup, memory training, PLL programming, and XPB/P2P routing use these constants during GPU initialization, suspend/resume, fault handling, and memory-management operations.
