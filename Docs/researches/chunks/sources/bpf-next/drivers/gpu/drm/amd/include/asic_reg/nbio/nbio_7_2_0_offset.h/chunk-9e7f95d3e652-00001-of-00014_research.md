## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

**Purpose:** Partial AMD GPU NBIO 7.2.0 register-offset header. It defines preprocessor constants mapping PCIe/NBIO configuration-space register names to byte offsets. The chunk contains only `#define` address constants and address-block comments; no functions, structs, bitfields, or executable code are visible.

**Important symbols/configuration:** The file is protected by `_nbio_7_2_0_OFFSET_HEADER`. Visible address blocks include NBIF root-complex config spaces for `DEV0_RC` and `DEV1_RC`, endpoint-function config spaces `DEV0_EPF0` through `DEV0_EPF6`, and PCIe bridge/root-port-like blocks `cfgBIFPLR0` plus the start of `cfgBIFPLR1`. Constants cover standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, interrupt fields), PCIe capabilities, MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, TPH, DPA, LTR, ARI, DLF, 16GT PHY/link registers, lane equalization/margining, and AMD GPU IOV vendor-specific GPUIOV registers.

**Dependencies:** This header has no includes in the visible chunk and depends only on C preprocessor use by consumers. It is likely consumed by AMD DRM register-access code alongside matching mask/shift headers, but that is not visible here.

**Integration role:** These macros provide stable symbolic names for hardware register offsets so driver code can access NBIO/PCIe config-space registers without hard-coded numeric literals. The repeated offset layouts across `EPF*`, `RC`, and `BIFPLR*` blocks let higher-level code select a block-specific prefix while using the same PCIe capability concepts.

**Risks:** Offsets are ABI/hardware-contract data; a wrong value can cause reads/writes to the wrong config register. Some names intentionally alias the same offset depending on mode/width, such as MSI address/data/mask variants at `0x00a8`, `0x00ac`, and `0x00b0`, so consumers must know the active capability format. The provided chunk is truncated at `cfgBIFPLR1_MSI_CAP_LIS`, so the file’s later definitions and closing guard are not visible.

**Study notes:** Treat this as generated or hardware-derived register metadata rather than logic. Compare blocks by prefix: `RC` blocks expose bridge/root-complex fields like slot/root status, while `EPF` blocks expose endpoint BARs, MSI-X, SR-IOV, PASID, and GPUIOV virtualization registers. Pay attention to units: offsets are byte offsets within each listed address block whose visible base address is `0x0`, not absolute MMIO addresses by themselves.
