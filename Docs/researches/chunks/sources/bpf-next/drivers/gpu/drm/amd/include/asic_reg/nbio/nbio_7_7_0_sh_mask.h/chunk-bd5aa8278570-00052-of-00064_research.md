## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register bitfield header. It contains C preprocessor constants for PCIe/NBIO configuration-space fields, expressed as paired `__SHIFT` and `_MASK` macros. There are no functions, types, includes, or executable logic visible here.

Important visible symbol families:

- `BIFPLR1_2_*`: tail of one PCIe root-port/register block, covering DPC, RP PIO logging/masking/severity/sys-error/exception, ESM capability/control/rate capability bitmaps, and 16GT/32GT link capability/control/status fields.
- `BIFPLR2_2_*`: start and large portion of another root-port block under `addressBlock: nbio_pcie0_bifplr2_cfgdecp`.
- Standard PCI/PCIe config fields are represented: vendor/device IDs, command/status, class/revision/header/BIST, bus and memory window registers, PM capability, PCIe capability, device/link/slot/root controls and statuses, MSI, SSID, VSEC, VC resources, device serial number, AER, secondary PCIe capability, lane equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM.
- Repeated lane macros `BIFPLR2_2_PCIE_LANE_0_EQUALIZATION_CNTL` through `LANE_15` expose the same downstream/upstream TX preset and RX preset hint fields for each lane.
- AER-related definitions include uncorrectable/correctable status, masks, severity, root error command/status, error source IDs, TLP header logs, and TLP prefix logs.
- ESM capability macros encode per-0.1G data-rate support as one bit per rate, e.g. `ESM_8P0G` through visible `ESM_21P7G` and beyond, split across numbered capability registers.

Dependencies and integration role are implicit from the header form: these macros are intended to be included by AMD DRM/NBIO code that reads, writes, masks, or composes hardware register values. The naming convention ties the bitfield constants to register names from a companion register-address header, which is not visible in this chunk. The values are part of the hardware/software ABI for programming PCIe root-port capabilities and error handling.

Risks:

- This is hardware-definition data; incorrect masks or shifts can silently program the wrong PCIe capability bits.
- Many fields repeat with near-identical names across `BIFPLR1_2` and `BIFPLR2_2`, so copy/paste or automated-generation drift is a realistic maintenance risk.
- Error-mask registers intentionally produce awkward names such as `...UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; consumers must distinguish the register name’s `MASK` from the field macro suffix.
- Several full-width and high-bit masks use `L`-suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`; kernel code generally handles these, but type assumptions matter when combining with signed intermediates.
- The provided chunk begins mid-definition context and ends mid-line, so completeness of the surrounding header guard, earlier macros, and trailing ESM capability definitions cannot be verified here.

Study notes: treat this file as generated register metadata, not hand-written logic. When reading AMDGPU NBIO code, search for these exact macro names near register access helpers; the meaningful behavior will be in the callers that apply `MASK`/`SHIFT` to MMIO or PCI config values.
