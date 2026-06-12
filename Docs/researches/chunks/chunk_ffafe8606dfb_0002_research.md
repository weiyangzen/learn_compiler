# Chunk Research: chunk_ffafe8606dfb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 2672-4991

## Scope

This chunk is a generated NBIO 4.3.0 register-offset header slice. It is data-only C preprocessor content: 2,192 `#define` constants and 32 visible `addressBlock` comments. It defines absolute configuration/register addresses for PCIe/NBIO blocks and contains no functions, structs, enums, inline helpers, or executable statements.

The range begins in the tail of the `cfgPSWUSCFG0_0` PCIe extended capability space, covering multicast, LTR, ARI, data-link feature, 16 GT/s PHY, lane equalization, lane margining, and 32 GT/s capability/status registers. It then covers the root-complex config space for device 0 RC0, physical endpoint function config spaces EPF0 through EPF3, BIF/RCC/NBIO control blocks at the `0x30200000` register aperture, shadow/SUM/SUC indirect-access windows, and virtual-function config spaces for EPF0 VF0 through the start of VF11.

The chunk ends mid-block at `cfgBIF_CFG_DEV0_EPF0_VF11_0_BASE_ADDR_6`; the remainder of VF11 and later VF blocks are outside this requested range.

## APIs And Data Defined

- The public API surface is a flat set of macro names beginning mostly with `cfg*`; each macro maps a symbolic NBIO/PCIe register name to an address literal.
- `cfgPSWUSCFG0_0_*` macros at `0xfffe00000304` through `0xfffe0000050c` expose PCIe switch/upstream config capability registers, including per-lane 16 GT/s equalization and margining fields.
- `cfgBIF_CFG_DEV0_RC0_*` macros define root-complex PCI config space at base `0xfffe10100000`, including standard PCI header fields, bridge window registers, power management, PCIe capability, slot control/status, MSI, SSID, vendor-specific capability, VC, AER, ACS, DLF, 16 GT/s lane/equalization/margining, and 32 GT/s link registers.
- `cfgBIF_CFG_DEV0_EPF0_0_*` through `cfgBIF_CFG_DEV0_EPF3_0_*` define physical endpoint-function config spaces at `0xfffe10200000`, `0xfffe10201000`, `0xfffe10202000`, and `0xfffe10203000`. These expose standard endpoint header/BAR/MSI/MSI-X registers plus PCIe capabilities such as AER, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, SR-IOV on EPF0/EPF1, multicast on EPF0/EPF1, ARI, VF resizable BARs, and high-speed link capability where present.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF10_0_*` define repeated virtual-function config spaces at `0xfffe10300000` plus `0x1000` per VF. Each complete VF block in this chunk has the standard endpoint header, BARs, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, TLP prefix logs, and ARI registers.
- The visible `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` block starts at `0xfffe1030b000` but is incomplete in this chunk, covering only standard header fields through BAR6.
- BIF/NBIO system and control macros include indexed config access windows (`cfgPCIE_INDEX`, `cfgPCIE_DATA`, `cfgPCIE_INDEX2`, high index registers), BIOS/SBIOS/driver/firmware scratch registers, MMIO register CAM/remap controls, interrupt controls, reset controls, doorbell controls, HDP flush/coherency controls, GPU address LUTs, ring-buffer registers, mailbox registers, BACO controls, pad controls, and GPUIOV/VF transaction-pending registers.
- RCC blocks define downstream/endpoint PCIe control/status/strap registers, DPA substate power allocation bytes, bus/config aperture registers, peer register ranges, captured host bus numbers, requester ID restore, LTR switch control, MSI-X vector table registers for EPF0 graphics vectors 0-3, and RCC strap registers for device/endpoint functions.
- Shadow/SUM/SUC macros define alternate/indirect config windows: `cfgSUM_INDEX`, `cfgSUM_DATA`, `cfgSUM_INDEX_HI`, `cfgSHADOW_*`, `cfgSUC_INDEX`, and `cfgSUC_DATA`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code at compile time when NBIO, PCIe, SR-IOV, reset, interrupt, doorbell, BACO, and register-access helpers need hardware addresses.

The implied consuming flow is:

1. A driver source file includes `nbio_4_3_0_offset.h` and the matching field mask/shift header.
2. Driver code references a macro directly, or token-pasting register-table macros construct a `cfg*` symbol.
3. Register access helpers use the numeric literal as an MMIO/config-space address or as an index/data target.
4. The hardware read/write affects PCIe config space, NBIO/BIF control state, RCC routing, doorbell/HDP flush state, interrupt delivery, SR-IOV VF layout, or power/link management.

Because this chunk is a generated address map, it influences runtime behavior only indirectly. A wrong literal or wrong symbolic name can send a later MMIO/config access to the wrong register while leaving C control flow unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the `0xfffe10...` range represent config-space state for RC0, EPF0-EPF3, and EPF0 VFs. Consumers can read identity/header/capability state, program command/BAR/MSI/MSI-X/control registers, and inspect AER/link/status registers through these addresses.
- Constants in the `0x3020...` and `0x3024...` ranges represent NBIO/BIF/RCC MMIO state. Consumers can affect reset sequencing, interrupts, link/power controls, BACO entry/exit timing, doorbell apertures, HDP coherency flush/invalidate operations, address LUTs, GPUIOV routing, mailbox communication, and MSI-X vector programming.
- The shadow and indirect-access registers provide stateful windows: writes to index registers such as `cfgPCIE_INDEX`, `cfgPCIE_INDEX_HI`, `cfgSUM_INDEX`, or `cfgSUC_INDEX` select a target, while paired data registers access the selected target. Consumers must preserve ordering around those accesses.
- Repeated VF blocks encode a `0x1000` stride from VF0 through VF11. SR-IOV setup code is likely to depend on this regular layout when mapping or validating virtual functions.
- Some duplicate addresses are intentional PCI layout aliases, not separate storage. Examples include MSI 32-bit/64-bit layout overlays such as `*_MSI_MSG_ADDR_HI` sharing an address with `*_MSI_MSG_DATA`, `*_MSI_MASK` sharing with `*_MSI_MSG_DATA_64`, and `*_MSI_MASK_64` sharing with `*_MSI_PENDING`.

## Dependencies

- The primary consumers are AMDGPU NBIO 4.3.0, PCIe, BIF, RCC, SR-IOV, interrupt, doorbell, HDP, BACO, and reset code that includes this generated offset header.
- The matching field-definition dependency is the NBIO 4.3.0 mask/shift header in the same generated register family, typically used to interpret or update bitfields for the offsets defined here.
- Register access depends on AMDGPU MMIO/config helpers capable of using absolute `cfg*` addresses and indexed windows such as PCIE/SUM/SUC index/data pairs.
- PCI/PCIe semantics are an external dependency: many offsets correspond to standard PCI config header fields and PCIe capabilities, while AMD-specific capability/register meanings require the generated mask header or hardware database.
- Cross-file register-table code may assume exact macro spelling. The `cfgBIF_CFG_DEV0_EPF<N>_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_*`, `cfgRCC_*`, and `cfgBIF_BX_PF_*` naming schemes are part of the compile-time interface.
- Neighbor chunks in this same header define the opening include guard, earlier NBIO blocks, and later VF/config blocks; this chunk is not a standalone complete header.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Any changed address literal can silently redirect hardware access to a different config register or NBIO control register.
- Macro names are API surface. Renaming an EPF/VF instance, changing suffix order, or normalizing names can break token-pasting users even when numeric addresses stay correct.
- Duplicate address values must be interpreted with PCI register layout context. MSI and MSI-X aliases in this chunk are expected overlays and should not be mechanically deduplicated.
- Repeated EPF and VF blocks look highly regular but are not identical. EPF0 and EPF1 include broader SR-IOV/multicast/VF-resize coverage than EPF2 and EPF3, and VF blocks are smaller than PF blocks. Copying one block's capability set across another would be risky.
- The complete VF blocks follow a visible `0x1000` stride, but this chunk ends in the middle of VF11. Chunk-local completeness checks will report missing VF11 capability/MSI/AER/ARI registers unless they account for the next chunk.
- Indirect windows such as PCIE/SUM/SUC index/data registers require ordered access by consumers. A report or refactor that treats index and data macros as independent plain registers can miss ordering and locking requirements.
- BIF/RCC control registers affect reset, interrupts, doorbells, HDP flushes, mailbox communication, BACO, address translation, and GPUIOV state. Incorrect accesses can have broader system effects than ordinary status reads.
- Many addresses are byte-granular PCI config offsets rather than uniformly 32-bit aligned MMIO registers, for example capability bytes and per-lane/per-substate byte fields. Consumers must use access widths appropriate to each field.

## Unresolved Cross-Chunk References

- Lines before 2672 contain the start of the `cfgPSWUSCFG0_0` block and the file's include guard/license context.
- Lines after 4991 contain the remainder of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*`, later VF config-space blocks, additional NBIO register groups, and the closing include guard.
- Field-level semantics for every register are unresolved in this chunk because masks/shifts and generated hardware descriptions are outside the requested range.
- The actual driver paths that use each macro are outside this chunk; this report can infer likely consumers from names but cannot prove all call sites from this slice alone.
- Absolute address interpretation for indirect/indexed windows depends on access helpers and hardware aperture setup outside the chunk.
