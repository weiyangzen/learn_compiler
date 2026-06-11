## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, types, includes, or executable logic visible here.

The visible chunk starts mid-token, so the first line is incomplete. It then covers `BIFPLR3_1` PCIe ESM lane equalization controls for 20GT and 25GT speeds, with per-lane downstream/upstream TX preset fields using low/high nibbles: shift `0x0` with mask `0x0F`, and shift `0x4` with mask `0xF0`. It also defines `BIFPLR3_1_PCIE_CCIX_TRANS_CAP` and `BIFPLR3_1_PCIE_CCIX_TRANS_CNTL` one-bit CCIX optimized TLP format support/enable fields.

Most of the chunk is the `addressBlock: nbio_pcie0_bifplr4_cfgdecp` register block, prefixed `BIFPLR4_1_`. It maps PCI/PCIe configuration-space-style fields: vendor/device IDs, command/status bits, revision/class/header/BIST, bridge bus and memory/io window registers, interrupt and bridge controls, vendor capabilities, PM capability/control, PCIe capability, device/link/slot/root capability-control-status groups, MSI, SSID, MSI map, vendor-specific enhanced caps, VC resources, serial number, AER, ACS, multicast, L1 PM substate, DPC, ESM, data link feature, 16GT PHY, and PCIe margining controls/status.

Important register families visible:

- `BIFPLR4_1_COMMAND`, `STATUS`, `SECONDARY_STATUS`, `IRQ_BRIDGE_CNTL`: classic PCI bridge enable/status/error bits.
- `BIFPLR4_1_DEVICE_CAP/CNTL/STATUS` and `DEVICE_CAP2/CNTL2/STATUS2`: PCIe device features such as payload size, read request size, FLR, LTR, ARI, atomic ops, OBFF, and emergency power reduction.
- `BIFPLR4_1_LINK_CAP/CNTL/STATUS` and `LINK_CAP2/CNTL2/STATUS2`: link speed, width, training, ASPM, retrain, bandwidth notifications, DRS, equalization status.
- `BIFPLR4_1_PCIE_LANE_0..15_EQUALIZATION_CNTL`: per-lane downstream/upstream TX preset and RX preset hint fields.
- `BIFPLR4_1_PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix logs, root error status/source ID: PCIe AER support.
- `BIFPLR4_1_PCIE_DPC_*` and `PCIE_RP_PIO_*`: Downstream Port Containment and root-port PIO error reporting.
- `BIFPLR4_1_PCIE_ESM_*`: extended speed mode capability bitmap fields spanning speed buckets from 8.0G through 28.0G.
- `BIFPLR4_1_LANE_0..15_EQUALIZATION_CNTL_16GT`: per-lane 16GT equalization presets.
- `BIFPLR4_1_LANE_0..14_MARGINING_LANE_*`: per-lane margining control/status fields; the chunk ends mid-definition for lane 14 status.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO register access code together with matching address/offset headers. The masks and shifts are ABI/hardware-contract data, not standalone logic. Callers likely combine these macros with MMIO/config-space reads and writes to isolate or update fields.

Integration risk is mainly data correctness. These constants must match the ASIC register specification exactly; off-by-one shifts or masks can alter PCIe link training, error reporting, power management, hotplug, ACS, DPC, or margining behavior. The repetitive generated layout reduces handwritten logic but increases copy/paste and regeneration risk. Fields whose names already include `MASK` produce macro names like `...MASK_MASK`, which is awkward but intentional in this naming scheme. Reserved fields are still exposed as full masks, so callers must avoid treating them as stable functionality unless supported elsewhere.

Study notes: read this file as a hardware schema. The prefix identifies the register block, the middle identifies the register, and the suffix identifies either bit position or field mask. Per-lane sections repeat structurally, so differences are mostly lane number and speed generation. For actual behavior, pair these definitions with the corresponding register address header and the driver code that reads/writes the fields.
