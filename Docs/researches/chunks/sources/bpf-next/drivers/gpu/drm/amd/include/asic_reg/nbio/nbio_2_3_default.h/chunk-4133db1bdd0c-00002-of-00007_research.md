## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO/NBIF register default header. It contains only preprocessor constants, each mapping a PCIe configuration-space register-like symbol to its hardware reset/default value for NBIO 2.3 device/function blocks and virtual functions.

Important symbol families visible here:

- `smnBIF_CFG_DEV0_EPF0_*_DEFAULT`: tail of EPF0 defaults, mostly PCIe enhanced capability defaults for ATS, Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH, Data Link Feature, 16GT PHY, PCIe margining, VF resizable BAR, and AMD GPU-IOV vendor-specific state.
- `smnBIF_CFG_DEV0_EPF1_*_DEFAULT`: EPF1 physical-function defaults. Notable identity/config values include vendor `0x1002`, device `0xab38`, adapter ID `0xab381002`, capability pointer `0x48`, interrupt pin `0x02`, PCIe capability `0x12`, and many PCIe/AER/SR-IOV/GPU-IOV defaults.
- `smnBIF_CFG_DEV0_EPF2_*_DEFAULT`: EPF2 defaults with vendor `0x1002`, device `0x7316`, class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x03`, `PROG_INTERFACE=0x30`, interrupt pin `0x03`, MSI control `0x86`, plus USB/SATA-named and PCIe capability registers.
- `smnBIF_CFG_DEV0_EPF3_*_DEFAULT`: EPF3 defaults with vendor `0x1002`, device `0x7314`, class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x80`, interrupt pin `0x04`, MSI control `0x82`.
- `smnBIF_CFG_DEV0_EPF0_VF0` through partial `VF23`: repeated virtual-function defaults. Most identity fields default to `0x00000000`, while `ADAPTER_ID_DEFAULT` is repeatedly `0x73101002`, capability pointer is `0x48`, PCIe cap list is `0xa000`, PCIe cap is `0x02`, MSI control is `0x82`, and AER/ATS/ARI defaults are mostly zero.

Dependencies are purely textual C preprocessor dependencies. This header likely integrates by being included from AMDGPU ASIC register code that needs symbolic reset values matching corresponding address/mask headers. There are no functions, types, includes, or compile-time logic in the visible chunk.

Integration role: these macros provide ABI-adjacent hardware constants for driver initialization, register programming, diagnostics, or generated register tables. The naming encodes hardware block (`NBIO/NBIF`), device/function (`DEV0_EPF*`), optional virtual function (`VF*`), register name, and `_DEFAULT` value.

Risks:

- Values are hardware-contract data; changing one macro can silently alter PCIe capability exposure, SR-IOV behavior, interrupt setup, BAR sizing, or error-reporting defaults.
- Repeated VF blocks are highly mechanical; copy/paste or generator drift could affect one VF while leaving neighbors unchanged.
- The chunk starts and ends mid-file, so header guards, provenance comments, adjacent EPF0 definitions, and the remainder of `VF23` are not visible.
- Many defaults are zero but not semantically equivalent; zero may mean disabled, unsupported, cleared status, or reserved depending on the register.

Study notes: read this alongside the matching `nbio_2_3_offset.h`/`*_sh_mask.h` style files if available, because this file gives default values but not register addresses or bit meanings. Pay special attention to nonzero constants such as capability-list links (`0x2c000000`, `0x41010025`, `0x4c010027`), class/device IDs, MSI controls, BAR controls, AER masks/severity, lane equalization values, margining lane controls, and GPU-IOV offsets.
