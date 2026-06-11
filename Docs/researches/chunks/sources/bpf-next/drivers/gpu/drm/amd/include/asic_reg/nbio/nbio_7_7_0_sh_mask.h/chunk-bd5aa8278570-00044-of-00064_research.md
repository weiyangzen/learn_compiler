## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated AMDGPU NBIO 7.7.0 register shift/mask header. It defines C preprocessor constants for PCIe/NBIO register bitfields, using the repeated pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is entirely macro data, not executable logic.

The chunk starts in the tail of `BIFP1_1` PCIe definitions, contains a large `addressBlock: nbio_pcie1_bifp2_pciedir_p` section, and begins the matching `BIFP3_1` section. The `BIFP2_1` and `BIFP3_1` symbols appear to be per-port/per-block replicated definitions with identical field layouts under different prefixes.

Important visible register groups include PCIe link control and training macros such as `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, and state-history registers `PCIE_LC_STATE0` through `PCIE_LC_STATE5`. These expose fields for link reset, ASPM/L1/L23 behavior, speed negotiation, Gen2 through Gen5 capability/status, link width reconfiguration, equalization, retimer/SRIS handling, and recovery behavior.

Power-management related symbols are concentrated around `PCIE_LC_L1_PM_SUBSTATE` through `PCIE_LC_L1_PM_SUBSTATE5`, including L1.1/L1.2 overrides, CLKREQ/refclk behavior, LTR threshold scale/value, common-mode restore time, FCH target address fields, and L1 substate abort/powerdown controls. These are hardware-facing fields where incorrect use could affect PCIe power-state transitions.

Error, replay, and flow-control definitions are also prominent: `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, `PCIEP_NAK_COUNTER`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, TX/RX credit allocation/advertisement/init/status registers, and posted/non-posted/completion flow-control registers. The error-injection macros are especially sensitive because they describe deliberate physical/transaction-layer fault injection controls.

Integration-wise, this header is a low-level hardware contract for AMD DRM driver code. Consumers are expected to combine these masks and shifts with register offsets from companion ASIC register headers, then read/modify/write MMIO or indirect hardware registers. The file has no visible includes or functions; its dependency is mainly naming and bit-layout consistency with the rest of the AMDGPU register access layer.

Risks are mostly ABI/hardware-interface risks: a wrong mask or shift silently targets the wrong bit, duplicated BIF port blocks invite copy/paste mistakes, and fields named `...MASK_MASK` occur where the register name itself ends in `MASK`, which can be confusing but appears intentional. The `L` suffix on constants also means consumers should be careful about type width/sign behavior in expressions, especially for high-bit masks like `0x80000000L`.

Study notes: read these macros as generated register metadata, not policy. To extract a field, use `(value & FIELD_MASK) >> FIELD__SHIFT`; to set a field, preserve unrelated bits unless the register documentation says otherwise. Do not infer reset values, read/write side effects, or safe programming sequences from this chunk alone; those require the full driver usage sites or hardware docs.
