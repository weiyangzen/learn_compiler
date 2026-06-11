## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe bridge/function configuration-space registers, primarily for `BIFPLR1_1_*` and the beginning of `BIFPLR2_1_*`. There is no executable logic here; the file is ABI/hardware-interface source used by driver code to extract, set, or validate individual register fields.

Important visible symbol groups:

- `BIFPLR1_1_DEVICE_*`, `LINK_*`, `SLOT_*`, `ROOT_*`: PCIe device/link/slot/root capability, control, and status bitfields.
- `BIFPLR1_1_MSI_*`, `SSID_*`, `MSI_MAP_*`: MSI capability, subsystem ID, and MSI mapping fields.
- `BIFPLR1_1_PCIE_*_ENH_CAP_LIST`: extended capability headers using common `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts.
- Advanced error reporting fields: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix logs, root error command/status/source ID.
- PCIe feature blocks: virtual channels, device serial number, ACS, multicast, L1 PM sub-states, DPC, RP PIO logging, DLF, 16GT PHY, lane equalization, lane margining, ESM, and CCIX/ESM controls.
- Repeated lane macros cover lanes `0..15` for equalization, margining control/status, 16GT presets, and ESM 20GT/25GT presets.
- The chunk transitions into `addressBlock: nbio_pcie0_bifplr2_cfgdecp`, defining conventional PCI/PCIe type-1 bridge config fields such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class code fields, bus numbers, I/O base/limit, memory base/limit, and prefetchable memory base/limit before truncating.

Dependencies are implicit C preprocessor consumers in AMDGPU NBIO/PCIe code. These macros depend on matching register-address definitions elsewhere, likely companion headers for offsets and register names. The visible macros use integer literals with `L` suffix and encode field width via masks, but provide no helper functions themselves.

Integration role: this header is a low-level contract between driver code and AMD NBIO hardware register layout. Driver code can combine register reads with `*_MASK` and `*_SHIFT` to decode capabilities/status, or construct writes for PCIe control, error handling, power management, lane training, margining, and CCIX/ESM configuration.

Risks and caveats:

- The chunk starts mid-definition and ends mid-symbol (`BIFPLR2_1_PREF_BAS`), so file guards, includes, earlier address blocks, and remaining fields are unavailable.
- Manual edits are high risk: wrong mask/shift values can silently corrupt PCIe configuration, error reporting, link training, power management, or security/isolation behavior such as ACS.
- Repeated lane/register patterns invite copy/paste drift; consumers should prefer existing macro names rather than deriving names ad hoc.
- Reserved fields are explicitly exposed as full-width masks in some registers; writing reserved bits can be unsafe unless hardware documentation says otherwise.

Study notes: read this as a hardware register map, not normal application code. Pair each `_MASK` with its matching `_SHIFT`; masks show field width and position, shifts show extraction/insertion offset. The `BIFPLR1_1` block covers richer PCIe capabilities and extended features, while the visible `BIFPLR2_1` block begins a standard bridge config-space layout.
