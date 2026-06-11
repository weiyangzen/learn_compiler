## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register field header. It defines C preprocessor constants for bit shifts and masks used to access PCI/PCIe configuration-space fields for `BIF_CFG_DEV0_EPF4_0` through the beginning of `BIF_CFG_DEV0_EPF7_0`. The visible content is entirely macro definitions; there are no functions, structs, includes, or executable logic in this slice.

Important symbol pattern: each register field has a `__SHIFT` and `__MASK` macro, for example `BIF_CFG_DEV0_EPF5_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `..._MASK`. These allow driver code to extract or compose bitfields from NBIO/PCIe config registers. The chunk covers common PCI header fields, PCIe capability registers, MSI/MSI-X, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, and ARI capability/control fields.

The file is organized by commented address blocks, including:
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`
- partial `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`

The EPF5 and EPF6 sections are highly repetitive and appear to mirror the same PCIe config layout per endpoint function. EPF4 is visible only at the tail end, mostly AER/BAR/power/DPA/ACS/PASID/ARI definitions. EPF7 begins with PCI header and power/PCIe capability fields but is cut off mid-macro.

Dependencies are implicit: consumers must know the corresponding register addresses from companion register-offset headers or tables, because this file only supplies field masks/shifts. Integration is likely through AMDGPU NBIO code that reads/writes ASIC registers and applies these macros for register packing/unpacking.

Risks are typical for generated hardware headers: incorrect masks or shifts would silently corrupt hardware programming, error reporting, interrupt setup, BAR sizing, or PCIe capability handling. Macro names are very long and repetitive, so copy/paste mistakes are hard to spot manually. Several masks use `L`-suffixed constants, including full-width `0xFFFFFFFFL`; consumers should use unsigned-width-aware operations to avoid sign/width surprises on unusual compilation targets.

Study notes: understand the naming convention first: `BIF_CFG_DEV0_EPF<n>_0_<REGISTER>__<FIELD>_{SHIFT,MASK}`. Compare parallel EPF sections when validating changes, since EPF5/EPF6 fields are expected to line up. For actual behavior, inspect call sites that combine these masks with register addresses; this chunk alone defines ABI-relevant bit layouts but not access policy.
