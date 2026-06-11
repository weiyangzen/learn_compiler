## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h` (partial chunk)

This chunk is a hardware register bitfield catalog for AMD display blocks in DCN 2.0.1. It defines paired `__SHIFT` and `__MASK` macros for packing/unpacking MMIO register fields, so its purpose is ABI-stable register programming rather than control-flow logic.

Important symbol groups visible here:
- `DIG0_*` / `DIG1_*`: digital encoder fields for front-end/back-end enablement, TMDS control, lane enable, FIFO status, CRC/test pattern generation, HDMI packet scheduling, audio formatter (`AFMT_*`), metadata engine, and double-buffer controls.
- `DP0_*` / `DP1_*`: DisplayPort link/video programming, including `DP_LINK_CNTL`, pixel encoding/depth, MSA timing/colorimetry, stream enable, FIFO overflow flags, DPHY training pattern/symbol/PRBS/scrambler/CRC/FEC/fast-training controls, DSC slice settings, and secondary-data-packet/MSE slot-allocation registers.
- `DC_*`, `UNIPHY*_*`: shared DC IO and PHY routing knobs such as generic clock selection, UNIPHY link enable/invert/xbar routing, pinstraps, and DCIO clock gating.
- `DC_GPIO_*`: DDC/AUX/HPD GPIO masks and direction/state fields for connector-side signaling.

Dependencies and integration role:
- These macros are only meaningful with matching register-address definitions and register read/write helpers elsewhere in the AMD DRM stack.
- Naming shows tight coupling to specific hardware blocks (`DIG`, `DP`, `UNIPHY`, `GPIO`) and instances (`0`, `1`, `A`, `B`), so callers likely build register words by OR-ing masked values shifted into place.
- The chunk is especially relevant to low-level link bring-up, HDMI/DP packet emission, audio transport, DSC/MST configuration, and hotplug/DDC/AUX plumbing.

Risks:
- This file is repetition-heavy and instance-specific; copy/paste misuse across `DIG0` vs `DIG1` or `DP0` vs `DP1` is an obvious hazard.
- Several registers expose status/ack/pending triplets (`*_PENDING`, `*_ACK`, `*_MASK`); confusing interrupt mask bits with event status bits would cause hard-to-debug hardware behavior.
- Because these are raw masks/shifts, type/width mistakes are unchecked at compile time; incorrect packing can silently target the wrong field.
- The chunk is partial and cuts off inside `DC_GPIO_HPD_A`, so any study or tooling built from it must treat the last block as incomplete.

Study notes:
- Read these macros by block, not linearly: `DIG` for encoder/HDMI/TMDS/audio, `DP` for link/protocol, `UNIPHY` for lane routing/PHY, `GPIO` for external connector pins.
- The `__SHIFT`/`__MASK` pairing implies a standard register-programming pattern: clear field with `MASK`, then insert `(value << SHIFT) & MASK`.
- `DP_SEC_*`, `HDMI_GENERIC_PACKET_*`, and `AFMT_GENERIC*` are the most protocol-packet-oriented regions; `DP_DPHY_*` and `UNIPHY*_*` are the most signal/PHY-oriented.
- `DP*_DP_DSC_*` and `DP*_DP_MSE_*` indicate this generation supports DSC and multi-stream slot allocation in the register model, even though behavior is not described in this header.
