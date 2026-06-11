## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

**Purpose:** This is an AMDGPU ASIC register-offset header for NBIO 7.7.0. The visible chunk defines preprocessor constants mapping PCI/NBIO configuration-space register names to byte offsets. It contains no executable code, types, functions, or bitfield masks in this chunk.

**Important symbols/configuration:** The header guard is `_nbio_7_7_0_OFFSET_HEADER`. Visible definitions are grouped by commented `addressBlock` names with `base address: 0x0`. Major blocks include `nbio_iohub_nb_nbcfg_nb_cfgdec`, `nbio_nbif0_bif_cfg_dev*_rc_bifcfgdecp`, endpoint-function blocks `cfgBIF_CFG_DEV0_EPF0` through `EPF6`, and PCIe physical/root-port-style blocks `cfgBIFPLR0`, `cfgBIFPLR1`, and a partial `cfgBIFPLR2`. Offsets cover PCI config header fields, PCIe capability structures, MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, BAR resize, DPA, LTR, ARI, DLF, 16GT/32GT link capability/status, lane equalization, margining, CCIX/ESM, and GPU IOV vendor-specific registers.

**Dependencies:** This header depends only on the C preprocessor. Consumers are expected to combine these offset macros with AMDGPU register access helpers and related field/mask headers, but those users are not visible in this chunk.

**Integration role:** The file provides stable symbolic offsets for low-level driver code that reads or writes NBIO/PCIe configuration registers for this ASIC generation. Its naming convention encodes topology and function: for example `cfgBIF_CFG_DEV0_EPF0_*` targets device 0 endpoint function 0, while `cfgBIFPLR0_*` targets BIF/PCIe port logic instance 0.

**Risks:** These constants are hardware ABI-like data; incorrect offsets can cause reads/writes to the wrong PCI config locations. Several names intentionally alias the same offset depending on PCI capability mode, such as `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both at `0x00a8`, or `MSI_MASK_64` and `MSI_PENDING` both at `0x00b0`; users must select meanings based on capability layout. The chunk ends mid-definition in `cfgBIFPLR2`, so the full header contents and final `#endif` are not visible here.

**Study notes:** Treat this as generated register-map material, not hand-authored logic. The address-block comments are the best guide for grouping. Compare repeated blocks carefully: root-complex blocks have bridge/root/slot registers; endpoint-function blocks expose BARs, MSI-X, SR-IOV, ATS/PASID, and function-specific capabilities; BIFPLR blocks add downstream/root-port features such as DPC, RP PIO, ESM, CCIX, and high-speed link controls.
