# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h/chunk-64d7100ab981-00001-of-00002_research.md` |
| 2 | 262144-378027 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h/chunk-64d7100ab981-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-64d7100ab981-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for DPCS 2.1.0 display PHY/DisplayPort control blocks. It defines `#define` constants for register field shifts and masks, not functions or data structures. The file is guarded by `_dpcs_2_1_0_SH_MASK_HEADER`.

Important symbols are organized by commented `addressBlock` groups and register names. The visible portion covers repeated instances for `DPCSTX0` through `DPCSTX3`, `RDPCSTX0` through `RDPCSTX3`, and `DPCSSYS_CR0` through `DPCSSYS_CR2`. Each field appears as a `__SHIFT` constant and a corresponding `_MASK` constant, e.g. `DPCSTX0_DPCSTX_TX_CNTL__DPCS_TX_FIFO_EN__SHIFT` with `DPCSTX0_DPCSTX_TX_CNTL__DPCS_TX_FIFO_EN_MASK`.

The covered register areas include transmit clock control, TX FIFO/reset/data ordering, CBUS control, interrupt status/masking/clear bits, PLL update address/data, debug configuration, RDPCS control/clocking, CR address/data access, SRAM power control, scratch/spare registers, DP Alt Mode access/blocking, PHY reset/power/loopback/lane controls, MPLL fractional/SSC/divider controls, fuse-derived PHY tuning fields, and generic PHY bus fields. Repeated lane fields are packed in regular 8-bit or nibble-like groups for lanes 0-3.

Dependencies are implicit C preprocessor consumers in AMD display driver code. This header depends only on inclusion by code that knows the matching register addresses, likely a companion `*_offset.h`/register header. It does not include other files and has no executable logic.

Integration role: these constants are ABI/hardware-interface relevant because driver register read-modify-write code will use the masks and shifts to encode exact hardware bit positions. The repeated `DPCSTXn`/`RDPCSTXn` namespaces allow per-transmitter code to target the same logical fields on different hardware instances without sharing symbol names.

Risks: any incorrect mask/shift silently writes or reads wrong hardware bits, affecting display PHY bring-up, clock gating, DP Alt Mode arbitration, lane power/reset sequencing, PLL programming, or interrupt handling. Several names contain doubled suffixes such as `...ERROR_MASK_MASK`, which is intentional-looking for fields named `*_MASK` but can be confusing in manual use. The chunk ends mid-definition at `RDPCSTX3_RDPCSTX_PHY_CNTL3__RDPCS_PHY_DP_TX1_RESET_MASK`, so later fields and the final include guard close are not visible here.

Study notes: read these symbols as generated register metadata, not authored control flow. Pair every `_MASK` with its matching `__SHIFT`; multi-bit fields require masking and shifting, while single-bit fields can often be tested directly. The visible pattern shows strong symmetry across TX instances, so differences, if any, should be checked carefully rather than assumed.

### Chunk 2: `chunk-64d7100ab981-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for DPCS/DPCSTX display PHY control blocks. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers the tail of `RDPCSTX3`, full/near-full `DPCSTX4` and `RDPCSTX4`, and CR access blocks `DPCSSYS_CR3`/`DPCSSYS_CR4`.

Important symbols are grouped by register comment headers. Each field has a `__SHIFT` and usually a matching `_MASK`, e.g. `RDPCSTX4_RDPCSTX_PHY_CNTL3__RDPCS_PHY_DP_TX0_RESET__SHIFT` with `..._MASK`. Major areas include TX clock/FIFO/reset control, CBUS control, interrupt status/clear/mask bits, PLL update address/data, debug configuration, PHY power/reset/control, per-lane DP TX controls, MPLLB fractional/SSC/divider programming, fuse-derived PHY tuning fields, DPALT/DMCU ownership controls, and generic in/out debug buses.

The file depends only on C preprocessor inclusion. The visible chunk has no includes, structs, functions, enums, or type dependencies. Constants use `L`-suffixed hexadecimal literals, so callers should treat them as register-width bit masks in C expressions.

Integration role: this header is consumed by AMD display driver code that reads, writes, or composes MMIO register values for DPCS 2.1.0 hardware. The naming convention encodes instance/block/register/field, allowing common register helper macros to shift values into place or mask fields out. `DPCSTX4_*` names appear to describe the fourth transmitter instance, while `RDPCSTX4_*` describes the related RDPCS register view/control surface.

Risks are mostly hardware-definition risks. A wrong mask or shift can silently program the wrong hardware bit, affecting display link bring-up, PLL state, clock gating, lane enablement, DPALT ownership, or interrupt handling. Several names contain repeated `_MASK_MASK` suffixes, such as `DPCSTX4_DPCSTX_INTERRUPT_CNTL__DPCS_TX_FIFO_ERROR_MASK_MASK`; this appears intentional from field names ending in `MASK`, but is easy to misuse or search incorrectly. Some fields are status/ack bits while others are command/enable/clear bits, so callers must not infer read/write semantics from the macro shape alone.

Study notes: read this as an ABI contract between driver source and ASIC register layout. The visible pattern repeats across lanes 0-3 and instances 3-4, so comparing same-named fields across instances is useful for spotting copy/generated consistency. Pay special attention to DPALT/DMCU access gating symbols like `RDPCS_ALLOW_DRIVER_ACCESS`, `RDPCS_DRIVER_ACCESS_BLOCKED`, and `*_RESERVED` mirrors, since those likely coordinate firmware versus driver ownership.
