# Chunk Research: chunk_f0fe7dbb3685_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 7552-10004

## Scope

This chunk is a generated-style NBIO 4.3.0 register offset header slice. It contains C preprocessor constants only: no functions, structs, enums, storage, conditionals, or executable statements are defined in the requested range.

The visible content is the PCIe/BIF configuration-space register map for SR-IOV virtual functions on `DEV0_EPF0`. The range starts in the middle of `VF0`, contains complete `VF1` through `VF14` blocks, and ends in the middle of `VF15`.

The chunk contains 2,393 `#define` lines: 1,197 register-offset macros and 1,196 `_BASE_IDX` macros. The one-extra register macro comes from the end boundary: `regBIF_CFG_DEV0_EPF0_VF15_PCIE_VENDOR_SPECIFIC_HDR` appears at line 10004, while its `_BASE_IDX` pair is just outside the chunk at line 10005.

## APIs And Data Defined

The public API surface is a macro namespace consumed by AMDGPU register helpers:

- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>` defines a DWORD-style NBIO register offset for virtual function `N`.
- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>_BASE_IDX` defines the SOC15 register-base table index. Every visible base index value in this chunk is `5`.
- Address-block comments identify per-VF blocks such as `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` with absolute hardware base addresses like `0x10161000`.

Visible virtual-function coverage:

- Tail of `VF0`: starts at PCIe link capability/control/status registers and continues through PCIe capability 2, MSI, MSI-X, vendor-specific PCIe capability, Advanced Error Reporting, TLP prefix logs, and ARI capability/control.
- Complete `VF1` through `VF14`: each block exposes the same PCI configuration header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP prefix, and ARI register families.
- Start and middle of `VF15`: covers the PCI configuration header through MSI/MSI-X and ends at `PCIE_VENDOR_SPECIFIC_HDR`; the rest of `VF15` is outside the chunk.

The complete VF blocks use a regular offset pattern. For example, `VF1` begins at `0x18400`, `VF2` at `0x18800`, and subsequent full blocks advance by `0x400`; their address-block comments likewise advance by `0x1000` from `0x10161000` through `0x1016e000`. Register names inside each full block include:

- PCI config identity/control fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class fields, cache/latency/header/BIST, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, CIS pointer, subsystem adapter ID, ROM base, capability pointer, and interrupt line/pin/min/max latency.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus the corresponding capability/control/status 2 and link 2 registers.
- MSI/MSI-X fields: MSI capability/control, message address/data, 64-bit data/mask/pending variants, MSI-X capability/control, table, and PBA.
- Extended PCIe capability fields: vendor-specific capability header/registers, AER status/mask/severity/capability/header-log registers, TLP prefix log registers, and ARI capability/control.

Several symbolic names intentionally share the same offset because they name subfields in the same PCI config DWORD. Examples include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, multiple class-code bytes at the same offset, `DEVICE_CNTL` and `DEVICE_STATUS`, and `LINK_CNTL` and `LINK_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Continue an already-open `VF0` block from `LINK_CAP`.
2. Define complete blocks for `VF1` through `VF14` in ascending virtual-function order.
3. Start `VF15` and stop at `PCIE_VENDOR_SPECIFIC_HDR`.

Runtime control flow is in consumers that include this header and issue register accesses through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, or related SOC15 offset macros. Those helpers combine the register macro with `reg##_BASE_IDX` and the device register-base table.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or branch.

The constants indirectly define the addresses used to inspect or program virtual-function PCIe state. Incorrect values could affect VF PCI identity/configuration, BAR decode, interrupt programming, PCIe link reporting/control, MSI/MSI-X setup, AER reporting, TLP-prefix diagnostics, ARI behavior, or vendor-specific PCIe capability handling.

Because these are offset macros only, they must stay synchronized with the matching field definitions in `nbio_4_3_0_sh_mask.h` and with the SOC15 NBIO base-address table. A correct field mask paired with the wrong offset, or a correct offset paired with the wrong base index, can target the wrong NBIO register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h` for NBIO 4.3 register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include this offset header for SMU 13 power-management paths that need NBIO registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines `SOC15_REG_OFFSET(ip, inst, reg)` as a token-pasting consumer of `reg##_BASE_IDX`; this is the key dependency that makes each `_BASE_IDX` macro part of the compile-time API.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` provides direct and PCIe register helpers such as `RREG32`, `WREG32`, `RREG32_PCIE`, and `WREG32_PCIE`; higher-level code can use the offsets from this header through those access layers.
- The authoritative source for the numeric offsets is external/generated ASIC register metadata. This file does not itself validate silicon correctness or register access permissions.

## Risks And Invariants

- The main invariant is exact register/base-index pairing. Every full visible register macro should have a matching `_BASE_IDX` macro with value `5`; line 10004 is a boundary exception whose base-index pair is outside the chunk.
- The repeated VF layout is a generated-header invariant. A copy/generation error can compile cleanly while pointing one virtual function at another VF's config-space region.
- Offsets are DWORD-style MMIO offsets, not byte offsets. The analogous `nbif_6_3_1_offset.h` configuration-space macros use byte-looking `cfg...` offsets, so mixing `reg...` and `cfg...` naming conventions would be a consumer-side bug.
- Shared offsets are expected for low/high halves or multiple fields in one PCI config DWORD. Deduplicating or "fixing" these aliases would break symbolic access patterns for individual fields.
- PCIe status/error macros in this chunk name hardware status, mask, severity, and log registers. Consumer code must respect hardware read/write semantics; this offset header does not distinguish read-only, write-one-to-clear, sticky, or side-effecting fields.
- MSI/MSI-X address/data/mask/pending registers and BAR registers are security-sensitive in SR-IOV paths. Wrong offsets could misroute interrupts, corrupt VF address decode, or expose/alter another function's configuration state.
- `VF15` is incomplete in this chunk. Any local analysis that assumes complete coverage of `VF15` would miss the remaining vendor-specific, AER, TLP prefix, and ARI macros.

## Unresolved Cross-Chunk References

- The beginning of `VF0` is before this range, including its address-block comment, base address, PCI config header, BARs, interrupt line/pin/min/max latency, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS`.
- The `VF15_PCIE_VENDOR_SPECIFIC_HDR_BASE_IDX` macro and the rest of `VF15` follow this range, including vendor-specific registers, AER registers, TLP prefix logs, and ARI capability/control.
- Earlier non-VF, PF, RCC, doorbell, strap, and NBIO blocks in this same offset header are outside the chunk.
- Later blocks after `VF15` and the file-level closing include-guard context are outside this chunk.
- Matching shifts/masks in `nbio_4_3_0_sh_mask.h`, SOC15 IP base setup, and all actual read/write sequencing live outside this macro-only slice.
