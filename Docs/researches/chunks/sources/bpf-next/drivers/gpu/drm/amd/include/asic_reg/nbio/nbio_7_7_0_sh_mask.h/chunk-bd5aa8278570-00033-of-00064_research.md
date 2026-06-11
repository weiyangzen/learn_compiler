## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO/PCIe register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `BIFP1_0_*` and `BIFP2_0_*` PCIe blocks. The visible code contains no functions or data structures, only preprocessor symbols used by driver code to compose, extract, or update hardware register fields.

Important symbol patterns:

- Each register field has a `__SHIFT` and `__MASK`, for example `BIFP2_0_PCIE_RX_CNTL__RX_IGNORE_CRC_ERR__SHIFT` and `..._MASK`.
- Register groups are annotated by comments such as `//BIFP1_0_PCIE_LC_CNTL`, `//BIFP2_0_PCIE_RX_CNTL`, and `// addressBlock: nbio_pcie0_bifp2_pciedir_p`.
- Major visible areas include PCIe RX control/error handling, RX/TX credit accounting, error injection, link controller state/training/speed/width controls, L1 PM substates, equalization coefficients for 8GT/16GT/32GT, save/restore controls, strap fields, and link-management event masks.

Integration role: this header is an ABI-like hardware-description layer for AMD GPU kernel driver register access. Other AMDGPU/NBIO code likely includes it alongside address headers and uses these constants with MMIO register read/write helpers. Correctness depends on exact numeric bit positions matching the silicon register spec.

Dependencies are implicit and compile-time only: C preprocessor inclusion by DRM AMDGPU sources. The constants use `L`-suffixed 32-bit hexadecimal masks and assume consumers apply appropriate shifting/masking logic. No local includes are visible in this chunk.

Risks and sharp edges:

- The chunk starts and ends mid-file; the first visible line appears truncated, and the last macro is incomplete.
- Field names can include repeated words like `MASK_MASK` for mask-register fields, which is awkward but intentional naming from the register database.
- Many `BIFP1_0_*` and `BIFP2_0_*` sections are structurally duplicated; copy/paste or generation drift would be hard to review manually.
- Any bad mask or shift can silently corrupt hardware configuration, especially link training, ASPM/L1 substates, error injection, and speed/equalization controls.
- Some fields span high bits, e.g. `0xE0000000L`, `0xFC000000L`, and `0xC0000000L`; consumers must avoid signed-int assumptions.

Study notes: treat this as generated register metadata rather than handwritten logic. For compiler or tooling research, useful things to examine are macro naming regularity, duplicate register schemas across instances, 32-bit bitfield extraction patterns, and how downstream code combines `*_SHIFT`/`*_MASK` with MMIO helpers.
