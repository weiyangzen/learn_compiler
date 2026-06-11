## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`

Partial view of an AMD DRM ASIC register bitfield header for DPCS 3.0.0. This chunk contains only preprocessor `#define`s: no functions, types, storage, or executable logic. Its purpose is to name bit shifts and masks for DisplayPort/PHY-related DPCS register fields so driver code can compose, extract, and update MMIO register values.

Important visible symbol groups:

- `DPCSTX4_*` / `DPCSTX5_*`: transmit-side control fields for TX clock, FIFO, PLL update address/data, CBUS control, and interrupt status/masking.
- `RDPCSTX4_*` / `RDPCSTX5_*`: richer RDPCS transmitter/PHY fields, including reset, SRAM control, lane FIFO enables, clock gating, DPALT state, interrupt clear/mask bits, PHY lane control, MPLL fractional/SSC configuration, fuse/equalization fields, and scratch/spare registers.
- `DPCSSYS_CR3_*` / `DPCSSYS_CR4_*`: CR address/data fields for RDPCS TX CR access, both 16-bit masked.
- `*_PHY_CNTL3`, `*_PHY_CNTL4`, `*_PHY_CNTL5`, `*_PHY_CNTL6`: per-lane four-lane layouts repeated at byte or nibble intervals, covering lane reset/disable/ready/data enable handshakes, termination/inversion/equalization, link rate/width/detect-RX, P-state, MPLL enable, and DPALT control.
- `*_DMCU_DPALT_*`: DP alternate-mode access/blocking and DMCU-reserved mirror/control fields.
- `*_FUSE*`: fuse-derived PHY equalization and PLL/DCO calibration fields.

Dependencies are implicit C preprocessor use only. The header is meant to be included by AMDGPU/DRM display code that knows the register addresses and performs read-modify-write operations using these masks and shifts. This chunk provides field metadata, not register offsets or access helpers.

Integration role: this file is ABI/binary-tooling relevant because the numeric masks encode hardware register layout. Any consumer that writes DPCS registers depends on these exact constants matching the ASIC spec. The repeated `4` and `5` blocks indicate separate hardware instances with nearly identical layouts; driver code may select instance-specific macro sets or generate instance tables elsewhere.

Risks and sharp edges:

- Many names end in `MASK_MASK`, e.g. `DPCS_TX_FIFO_ERROR_MASK_MASK`; this is intentional-looking generated naming for a field named `*_MASK`, but easy to misread.
- `L`-suffixed constants assume normal kernel integer widths; values such as `0x80000000L`, `0xFFFFFFFFL`, and high-bit masks should be handled with unsigned-aware code when combined or shifted.
- Register fields include status, clear, request/ack, reset, and power-control bits. Misusing a mask in read-modify-write code can clear interrupts, wedge handshakes, or disable PHY/clock paths.
- The chunk starts mid-file and ends with `#endif`; include guards, register address definitions, and earlier instances are not visible here.
- Duplication across instance 4 and 5 is high. Manual edits would be risky; this looks generated from an ASIC register database.

Study notes: read this as a field map, not behavior. Pair each `__SHIFT` with its matching `MASK` to encode/decode values. For multi-bit fields, mask first, then shift; for single-bit controls, use the mask directly. When comparing instance 4 and 5, the visible layouts appear structurally identical, so meaningful differences would likely be outside this chunk or in address definitions.
