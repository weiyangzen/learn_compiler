# Chunk Research: chunk_bcaf83c90c4d_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 46555-48982

## Scope

This chunk is a generated AMD NBIO 4.3.0 register bitfield header slice. It contains preprocessor constants only: PCI/NBIO configuration-space register fields are exported as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macros. There are no C functions, structs, enums, storage definitions, includes, or executable statements in this line range.

The visible range contains 2144 `#define` statements: 1069 shift constants and 1174 mask constants. The mismatch is caused by chunk boundaries and because `_MASK` appears both as a macro suffix and as part of some register/field names such as MSI mask and AER error-mask registers.

The chunk covers three logical regions:

- Tail of `BIF_CFG_DEV0_EPF0_VF14`, beginning inside the `DEVICE_CAP` masks and continuing through PCIe device/link capability, MSI/MSI-X, vendor-specific enhanced capability, Advanced Error Reporting, TLP/header log, and ARI fields.
- Full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, defining the same PCI configuration and PCIe capability layout for virtual function 15 on endpoint function 0.
- Start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining endpoint function 1 base PCI configuration, PM capability, PCIe device/link, MSI/MSI-X, vendor-specific capability, device serial number, AER, BAR resizing/enhanced BAR controls, power budget, Dynamic Power Allocation, secondary PCIe/link equalization, ACS, PASID, Multicast, and the beginning of LTR capability fields.

## APIs And Exports

The public API is the generated macro namespace consumed by AMDGPU NBIO, SMU, and display/resource code together with companion offset headers. This header supplies bit positions and masks only; register addresses are provided by `nbio_4_3_0_offset.h`.

Important exported surfaces visible here:

- PCI configuration header fields for EPF0 VF15 and EPF1: vendor/device IDs, command/status bits, revision/class codes, cache line/latency/header/BIST fields, BARs 1-6, CardBus CIS pointer, adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI command/status controls: I/O, memory, bus master, special cycle, memory-write-invalidate, VGA palette snoop, parity-error response, SERR enable, fast back-to-back enable, interrupt disable, capability-list status, 66 MHz capable, master data parity error, DEVSEL timing, target abort, master abort, signaled system error, detected parity error, and interrupt status.
- PCIe capability blocks for VF14, VF15, and EPF1: capability-list linkage, PCIe capability version/device-port metadata, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X surfaces: MSI capability header, message control, low/high message address, message data, extended message data, 32-bit and 64-bit mask/pending registers, MSI-X message control, table offset/BIR, and PBA offset/BIR fields.
- PCIe enhanced capabilities: vendor-specific, AER, ARI, and for EPF1 additionally device serial number, BAR capability/control groups, power budget, DPA, secondary PCIe, ACS, PASID, MC, and LTR.
- AER fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log dwords, and TLP prefix log dwords. Covered uncorrectable conditions include DLP, surprise down, poisoned TLP, flow-control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, TLP-prefix blocked, and poisoned TLP egress blocked.
- EPF1-only security/translation and topology controls: ACS source validation, translation blocking, peer-to-peer request/completion redirect, upstream forwarding, egress control, direct translated P2P, I/O request blocking, memory-target access controls, and unclaimed request redirect; PASID enable and permission controls; multicast group/window/address/receive/block controls.

## Control Flow

There is no executable control flow in this chunk. The generated declaration order is the only local ordering: register comments name a logical register, then field shift macros and mask macros follow.

The hardware workflows implied by the field names are outside this header:

1. PCI enumeration and capability walking use ID, class, BAR, capability pointer, and enhanced-capability `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
2. Driver initialization or virtualization setup can enable command bits, bus mastering, memory space, PCIe error reporting, link settings, MSI/MSI-X delivery, ARI, PASID, ACS, DPA, multicast, LTR, and EPF1 BAR controls by composing these masks with register offsets.
3. Error handling code can read AER status/log fields, mask selected errors, classify severity, and clear or report hardware-owned status according to PCIe semantics implemented elsewhere.
4. Link management code can inspect and program speed, width, ASPM/power-management, retrain, common clock, target link speed, equalization, lane error status, lane equalization presets, and link bandwidth notification fields.
5. Power-management paths can use PM capability/status, power budget, DPA substate power allocation, LTR latency values, OBFF/LTR controls, and emergency power-reduction fields.

Any sequencing, polling, write-one-to-clear behavior, lock handling, or read/modify/write policy is implemented in consumer code and hardware documentation, not in this macro-only header.

## State And Data Semantics

The constants describe packed PCI configuration and PCIe extended-capability register fields. They do not define C-owned mutable state; the state is hardware/configuration-space state selected by the matching offset macros.

Common data patterns visible in this chunk:

- Single-bit controls and status flags use masks such as `0x0001L`, `0x8000L`, `0x00000001L`, and `0x80000000L`.
- Multi-bit packed fields cover payload/read-request sizes, link speed/width, power-management support, exit latency, port number, completion-timeout ranges, OBFF mode, MSI multiple-message capability/enable, table/PBA BIR, AER first-error pointer, ECRC generation/check enable/capable bits, BAR size/supported-size fields, power-budget data scale/type/rail, DPA substate indexes, lane presets, ACS egress vector size, PASID width, MC group/window fields, and LTR latency values/scales.
- Full-register data fields use `0xFFFFFFFFL`, including MSI address/data-related fields, AER header/TLP prefix logs, device serial number dwords, MC address/receive/block bitmaps, and similar payload registers.
- Repetition is central to the generated API: EPF0 VF14 and VF15 expose nearly identical virtual-function PCIe layouts; EPF1 exposes a larger physical-function layout; lane equalization registers repeat for lanes 0 through 15 with the same downstream/upstream preset and hint fields; BAR controls repeat for BAR1 through BAR6.
- Several fields represent write-sensitive or policy-sensitive hardware controls, including `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DIS`, `ENTER_COMPLIANCE`, MSI/MSI-X enable and mask bits, AER mask/severity fields, ARI enable, ACS redirect/blocking controls, PASID enable, MC enable/block maps, DPA control, and target link speed/equalization fields.

## Dependencies And Integration

This header belongs to `drivers/gpu/drm/amd/include/asic_reg/nbio/` and follows the AMDGPU generated register convention:

- `nbio_4_3_0_offset.h` provides the corresponding register offsets.
- `nbio_4_3_0_sh_mask.h` provides shifts and masks for bitfield composition and extraction.
- Consumer code combines offsets, shifts, and masks through AMDGPU register helpers and direct PCI/NBIO access paths.

Repository-visible include users of `nbio_4_3_0_sh_mask.h` include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

Display resource files include the matching offset header, so the broader NBIO 4.3.0 register set is also part of display/resource integration even when this specific `_sh_mask` header is not directly included there in the searched C files.

## Risks

- Generated masks are high-impact hardware data: a bad shift or mask compiles cleanly but can program the wrong PCIe/NBIO bit at runtime.
- This chunk starts and ends mid-register context. VF14 `DEVICE_CAP` shift definitions and early masks are before line 46555; EPF1 `PCIE_LTR_CAP` continues after line 48982.
- Repeated VF, PF, BAR, lane, MSI, AER, and enhanced-capability blocks create generator-drift risk. Similar-looking fields should not be assumed interchangeable without checking the matching offset and hardware instance.
- Access semantics are not encoded. AER status bits, PCI status bits, MSI/MSI-X masks, FLR initiation, link retraining, compliance entry, ACS/PASID/ARI controls, and multicast block maps may require specific write/clear ordering.
- Security and isolation fields are present in EPF1 ACS/PASID/ARI/MC blocks. Incorrect programming can affect peer-to-peer routing, I/O blocking, translated requests, PASID-tagged transactions, or multicast filtering.
- Link and power-management fields interact with platform policy and link partner behavior. Incorrect target speed, equalization preset, ASPM, LTR, DPA, or power-budget values can cause link instability, performance loss, power regressions, or device errors.
- Many masks use the `L` suffix, including high-bit and full-width values such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should avoid signed arithmetic assumptions and use the register-helper conventions already used by AMDGPU.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP`, including the register comment, field shifts, and early masks. This chunk begins at the tail masks for that register.
- Earlier chunks likely define EPF0 VF0 through VF14 setup before this tail section. The final report should reconcile whether VF14 and VF15 are generated as a repeated SR-IOV virtual-function sequence.
- The next chunk contains the rest of `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` after `LTR_MAX_NS_LATENCY_SCALE` and any following EPF1 or later endpoint-function capability definitions.
- Register offsets and address-block base placement are not visible in this chunk; resolve them in `nbio_4_3_0_offset.h`.
- Runtime call sites for each individual macro are outside this range. The visible include sites identify NBIO and SMU consumers, but this chunk alone does not prove which VF/PF capability masks are actively used on each ASIC variant.
