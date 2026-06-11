## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register bitfield header. It contains only C preprocessor `#define`s for register field shifts and masks, used by driver code to read, write, or compose MMIO/register values without hard-coded bit positions.

Important symbol groups visible here:

- `SYSHUB_*`: system hub clock, idle, scratch, mask, hang, reset-source, deep sleep, and clock-gating controls. Notable fields include per-VF/PF idle masks, `SYSHUB_MGCG_CTRL_*` medium-grain clock-gating controls, `SYSHUB_DS_CTRL*_SHUBCLK` deep-sleep controls, and `SYSHUB_SELECT_SHUBCLK` USB selection bits.
- `HST_CLK0_*` and `DMA_CLK0_*`: host/DMA client reset behavior and QoS controls, including FLR/link-reset reset enables, static QoS override, and read/write WRR weights.
- `NIC400_*`: ARM NIC-400 interconnect controls, mostly issuing override bits plus richer QoS/rate/flow/outstanding-transaction configuration for `NIC400_2_ASIB_{0,1}`.
- `SION_*`: SION decoder scheduling/credit allocation fields for clients `CL0` through `CL3`, plus `SION_CNTL_REG0/1` clock-gating override and livelock watchdog/hysteresis controls.
- `SHUB_*`: system hub reset controls, including PF/VF FLR reset masks, link reset bits, hard/soft reset enables, and SDP port resets.
- `GDC*RAS*`: RAS central, leaf control, status, and miscellaneous controls for GDC/SOC/SHUB paths. These define poison, parity, error-event, egress-stall, propagation, interrupt, and dummy-chain request fields.
- `BIF_CFG_DEV0_SWDS_*`: PCI/PCIe configuration-space definitions for device/vendor IDs, command/status, bridge windows, PM capability, PCIe capability, MSI, SSID, VSEC, VC, device serial number, AER, secondary PCIe, ACS, DLF, 16GT PHY, equalization, and margining registers.

Dependencies are implicit: this file provides constants consumed by AMDGPU/NBIO register access code elsewhere. It does not include functions, types, include guards, or register addresses in the visible chunk. The macros are meant to pair with companion register-offset headers and common AMD register helpers that shift/mask values.

Integration role: this is ABI/hardware-interface source. The names encode hardware register blocks and fields, so downstream code can use stable symbolic constants for direct register programming and status decoding. Correctness depends on exact bit positions and masks matching the ASIC register specification.

Risks and caveats:

- The chunk begins mid-definition and ends mid-definition, so file-level guards, licensing, includes, and complete macro coverage are not visible.
- Many repeated lane/client/VF macros are mechanically generated; copy-generation errors would be hard to spot manually but would directly corrupt hardware register access.
- Several masks use `L` suffix and include high bits such as `0x80000000L`; signedness assumptions may matter if used in signed integer expressions.
- Similar names such as `*_MASK_MASK` in error-mask registers are intentional-looking generated names but easy to misuse or search poorly.
- Reserved fields are exposed as masks in some PCIe capability registers; writing reserved bits would be risky unless caller code preserves hardware-defined values.

Study notes: read this header as a bitfield map, not executable logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; callers typically clear `FIELD_MASK`, shift a value by `FIELD__SHIFT`, and OR it into the register value. For this chunk, the main architectural areas are SYSHUB power/reset/QoS, NIC400 interconnect QoS, SION credit scheduling, GDC RAS reporting, and PCIe config/capability layout for device 0 downstream switch/config space.
