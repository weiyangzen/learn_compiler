## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.3 hardware. It defines `#define` constants for register field shifts and masks, using the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The file is data-only C preprocessor configuration: no functions, types, control flow, or runtime logic are visible.

Important visible register groups include:

- `GCEA_*`: GC EA arbitration, SDP credits/reserves, priority/urgency/quantum controls, latency sampling, perf counters, MAM controls, ECC/DSM/error-injection status, probe mapping, and SDP enable/power gating controls.
- `RMI_*`: RMI general controls/status, XBAR and demux arbitration, UTCL1 controls, scoreboard state, XNACK/debug/status, clock control, and spare registers.
- `ATC_L2_*`: ATC L2 translation/cache controls, cache data access fields, clock/power controls, DSM/ECC controls, CE/UE error status.
- `VM_L2_*`, `VML2_*`, `UTCL2_*`: VM L2 cache, invalidation, protection fault controls/status/address reporting, identity aperture registers, parity/ECC controls, and error status fields.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code that reads/writes MMIO registers and composes bitfields. It depends on companion register address headers or generated register access helpers not shown here. The constants are ABI/hardware-interface relevant because mask/shift values encode exact register layout.

Integration role: driver code can use these macros to set or extract fields, for example by shifting a value by `*_SHIFT` and masking with `*_MASK`. The visible `addressBlock` comments partition fields by hardware decode block, including `xcd0_gc_ea_gceadec2`, `xcd0_gc_ea_pwrdec`, `xcd0_gc_rmi_rmidec`, `xcd0_gc_utcl2_atcl2dec`, and `xcd0_gc_utcl2_vml2pfdec`.

Risks and gotchas:

- This is a partial chunk: it starts mid-definition and ends truncated at `UTCL2_CE_ERR_STA`, so include guards, generated provenance, full register coverage, and trailing definitions are unavailable.
- Several names contain repeated `MASK` tokens, such as `RMI_CLOCK_CNTRL__DYN_CLK_RB0_BUSY_MASK_MASK`; that appears to reflect field names ending in `_MASK`, not necessarily a typo.
- Many fields control fault behavior, cache invalidation, ECC injection, interrupt/crash policy, and request blocking. Incorrect use can cause hangs, missed faults, false fatal errors, or corrupted diagnostics.
- Masks use `L` suffix constants and include full-width values such as `0xFFFFFFFFL` and high-bit masks like `0x80000000L`; callers should use unsigned-width-safe operations when combining or shifting.

Study notes: read this as a hardware map, not as hand-authored logic. The repeated layout patterns are useful: groups of 4 or 8 virtual channels, read/write symmetry, low/high error status pairs, and CE/UE variants. For deeper understanding, pair these masks with the matching register offset header and call sites that write `VM_L2_*`, `ATC_L2_*`, `RMI_*`, or `GCEA_*` registers.
