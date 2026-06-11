## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6.0 register bitfield header. It contains only C preprocessor constants: `__SHIFT` and `_MASK` macros mapping hardware register fields to bit positions and masks. There are no functions, structs, includes, or executable logic visible here.

**Purpose:** define bit encodings for display I/O hardware blocks, especially DisplayPort AUX, DDC/I2C, DIO/DCIO, GPIO, PHY routing, and perf monitor registers. These macros are ABI-relevant for MMIO register programming because they encode the hardware contract.

**Important symbols/configuration:**
- `DP_AUX2_*`, `DP_AUX3_*`, `DP_AUX4_*`: repeated AUX channel register fields for control, software transactions, link-service status, DPHY TX/RX timing/status, GTC sync, interrupt handling, and PHY wake control.
- `DIO_DPIA_MUX{0..3}_DIO_DPIA_MUX_CONTROL`: enables/resets DPIA muxes and selects DIG DP source.
- `DC_I2C_*`: I2C/DDC controller fields for transaction control, arbitration, interrupts, SW/HW status, DDC speed/setup, transaction descriptors, data FIFO/index access, EDID detect, and read-request interrupts.
- `DIO_*`: display I/O status, scratch registers, ALPM wake status, memory power state/control, clock gating, power management, HDMI RX status timer, PSP interrupt status/clear, link encoder selection, and DIG stream mapper controls.
- `DC_PERFMON18_*`: perf counter/perfmon control, state, interrupt, and counter value fields.
- `DCIO_*`, `UNIPHY*_*`: generic DCIO controls, reference clock selection, UNIPHY lane inversion/crossbar routing, write-command delay, pinstraps, intercept state, pattern generator, GSL/genlock/swaplock pad controls, and soft reset bits.
- `DC_GPIO_*`: GPIO masks, output/input enable/value fields, DDC pad mode/polarity/drive-strength fields for DDC1-5 and DDCVGA, plus generic GPIO controls.

**Dependencies:** visible code has no direct include or type dependencies. It depends conceptually on consumers using the exact macro names and pairing each `__SHIFT` with the corresponding `_MASK`. Register address macros are not in this chunk, so this file likely complements another address-definition header, but that is not visible here.

**Integration role:** this header is a low-level register field map for AMD display driver code. Higher-level register helpers can use these constants to compose, extract, or update MMIO fields without hardcoding numeric bit positions. The repeated AUX/DDC/DIG/UNIPHY blocks indicate per-link/per-channel hardware programming surfaces.

**Risks:**
- Any incorrect shift or mask silently programs the wrong hardware bits.
- Many fields are repeated across numbered blocks; copy/paste or generation errors are easy to miss.
- Names like `*_MASK_MASK` are intentional for fields named `*_MASK`, but can be confusing during manual review.
- Some aliases share the same bit, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; consumers must understand whether the field is read/write, status, or command.
- Reset, power, clock-gating, GPIO, AUX, and I2C fields can affect display bring-up, EDID reads, hotplug behavior, and PHY routing.

**Study notes:** treat this as hardware data, not business logic. The useful review strategy is consistency checking: numbered instances should match unless the hardware block intentionally differs, masks should align with shifts and field widths, and control/status/ack fields should be interpreted using the matching register documentation or nearby driver usage.
