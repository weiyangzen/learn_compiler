## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`

**Purpose:** This is an AMD GPU GMC 7.0 register field mask/shift header. The visible chunk defines C preprocessor constants for bit masks and bit positions used to encode/decode hardware register fields. It contains no functions, structs, or runtime logic.

**Important symbols/configuration:** The file is guarded by `GMC_7_0_SH_MASK_H`. Macros follow the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, typically representing 32-bit register fields. Visible register groups cover memory controller configuration and arbitration (`MC_CONFIG`, `MC_ARB_*`), CITF/hub/RPB/XPB/XBAR paths (`MC_CITF_*`, `MC_HUB_*`, `MC_RPB_*`, `MC_XPB_*`, `MC_XBAR_*`), VM/TLB/aperture controls (`MC_VM_*`, `ATC_*`), performance counters, ECC/GECC status and debug fields, clock/power gating fields, and PASID/VMID mapping registers.

**Dependencies:** The chunk has no `#include`s and depends only on the C preprocessor. Its consumers are expected to combine these constants with register addresses from companion ASIC register headers and with driver read/modify/write helpers elsewhere.

**Integration role:** This header is ABI/binary-tooling-relevant because the numeric masks and shifts encode the hardware programming interface for GMC 7.0. Driver code can use these constants to preserve unrelated register bits, set feature flags, poll status bits, configure VM apertures/TLBs, program memory-controller arbitration, and collect hardware performance counters.

**Risks:** Incorrect values here would silently misprogram hardware registers. Full-width masks such as `0xffffffff`, high-bit fields such as `0x80000000`, repeated per-instance blocks, and many near-identical client throttle/credit definitions make copy/paste errors hard to spot. Some fields are named reserved/debug/TBD, so consumers should avoid treating them as stable behavior without hardware documentation. The provided chunk is truncated at `#define GMCON_M`, so the file’s ending and final guard closure are not visible here.

**Study notes:** Read macro pairs together: mask identifies occupied bits, shift gives the LSB position for extracting or composing values. Repeated register families reveal hardware symmetry, e.g. read/write variants, MCDW/MCDX/MCDY/MCDZ channels, VMID0-15 PASID mappings, and performance counter slots 0-3. This file is best studied alongside code that uses these symbols, since the header itself documents layout but not legal values or sequencing requirements.
