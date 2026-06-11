## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a partial view of an AMDGPU MMHUB 9.4.1 register shift/mask header. It contains `#define` constants for bitfield positions and masks used to program or decode DAGB register blocks, mainly the tail of `DAGB5`, a full-looking `DAGB6` block, and the beginning of `DAGB7`.

Purpose: provide compile-time bitfield metadata for MMHUB DAGB registers. Each register field is represented by paired macros like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling driver code to construct, update, or inspect 32-bit MMIO register values without hard-coded bit arithmetic.

Important symbols/configuration:
- `DAGB5_*`: visible portion covers write data/address DAGB burst and lazy timer controls, VC write controls, credits, pending/busy status, snoop override, delay, misc controls, FIFO/credit fullness, performance counters, and reserved registers.
- `DAGB6_*`: defines read and write client controls for clients `0..15`, read/write global controls, GMI controls, DAGB enable/self-init/WHOAMI fields, per-client max burst/lazy timer fields, VC controls `0..7`, TLB/data/misc credits, pending/busy status, clock gating controls, FIFO/credit status, performance counter configuration/results, and reserves.
- `DAGB7_*`: begins another repeated DAGB decoder block; visible part defines `RDCLI0` through part of `RDCLI9`.
- Common repeated fields include `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Credit and bandwidth fields use compact bit allocations, often 3 to 8 bits wide; many status registers expose full-width `BUSY` or `ENABLE` masks as `0xFFFFFFFFL`.

Dependencies are implicit C preprocessor usage only. This header has no functions, types, or includes in the visible chunk. It depends on consuming AMDGPU code knowing the matching register address definitions elsewhere and applying these masks with standard register read/modify/write helpers.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Any code configuring MMHUB arbitration, virtual channel routing, clock gating, TLB credits, outstanding request limits, snoop override, or performance counters for this ASIC revision will rely on these exact bit positions matching the hardware specification.

Risks:
- Manual edits are high risk because many blocks are mechanically repeated with only the DAGB index changed; a single wrong shift or mask silently corrupts MMIO programming.
- The chunk starts and ends mid-file, so surrounding include guards, address definitions, and remaining `DAGB7` fields are not visible.
- Some full-width masks use `L` suffix; consumers should avoid signed-width assumptions when combining with 32-bit register values.
- Repeated structures make copy/paste drift hard to notice, especially between read/write variants and DAGB5/6/7 blocks.

Study notes: read this as generated register metadata, not behavioral code. The useful pattern is `field_value << SHIFT` combined with `MASK` for clearing or extracting. `DAGB6` is the clearest complete template in this chunk: it shows the standard layout repeated for read clients, write clients, virtual channels, credits, status, misc control, clock gating, and perf counters.
