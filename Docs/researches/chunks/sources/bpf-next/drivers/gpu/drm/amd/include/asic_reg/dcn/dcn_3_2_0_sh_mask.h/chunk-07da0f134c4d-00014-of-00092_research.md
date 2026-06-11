## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD DCN 3.2 display blocks. It defines `#define` constants for register field shifts and masks, using the naming pattern:

`<BLOCK>_<REGISTER>__<FIELD>__SHIFT` and `<BLOCK>_<REGISTER>__<FIELD>_MASK`

The visible region covers DisplayPort and DIG/HDMI register fields for `DP3`, `DIG3`, `DP4`, and the beginning of `DIG4`.

Important visible register groups include:

- `DP3_*` and `DP4_*`: DisplayPort link, stream, MSA, DPHY, FEC, CRC, MST/MSE, DSC, ALPM, GSP secondary packet, metadata, and double-buffer control fields.
- `DIG3_*` and partial `DIG4_*`: digital frontend/backend, HDMI packet control, generic packets, ACR timing, TMDS control, FIFO status/control, CRC, and test-pattern fields.
- Address block comments identify hardware regions such as `dcn_dc_dio_dig3_dispdec`, `dcn_dc_dio_dp4_dispdec`, and `dcn_dc_dio_dig4_dispdec`.
- Many DP3 and DP4 definitions are structurally identical with only the instance number changed, suggesting replicated display engine instances.

There are no functions, structs, includes, or runtime logic in the visible chunk. The “dependencies” are implicit: driver code elsewhere can include this header to compose MMIO register values by masking and shifting fields. These macros likely pair with separate register-offset headers and register access helpers, but those are not visible here.

Integration role: this file is ABI/hardware-interface source. Correct constants are essential for programming GPU display hardware. The masks encode exact bit layouts for link training, stream enable/disable, DisplayPort secondary data packets, HDMI infoframes, audio clock regeneration, FIFO control, and low-power link behavior.

Risks and cautions:

- The chunk starts mid-definition (`SABLE_MASK`) and ends mid-mask (`0x00000`), so this is only a partial view and cannot be validated as a complete compilable header.
- Any incorrect shift/mask value can silently corrupt adjacent register fields.
- Repeated instance blocks increase copy/paste risk; DP3/DP4/DIG3/DIG4 consistency matters.
- Several fields are status/ack/pending bits; misuse could cause missed interrupts, stuck pending state, or unsafe update sequencing.
- Constants use `L` suffix and large masks such as `0x80000000L`; consumers must handle signedness carefully when mixing with narrower or signed types.

Study notes:

- Read each macro pair as: clear field with `~MASK`, then write `(value << SHIFT) & MASK`.
- DP secondary packet controls are spread across `DP*_DP_SEC_CNTL*`, `DP*_DP_GSP*_CNTL`, and `DP*_DP_GSP_EN_DB_STATUS`.
- HDMI generic packet support is split into enable/send control, immediate-send status, per-packet line registers, and double-buffer pending status.
- ALPM/AUX-less ALPM definitions indicate link low-power sleep/wakeup timing is register-programmed with separate send, pending, immediate, line, frame, and interrupt fields.
