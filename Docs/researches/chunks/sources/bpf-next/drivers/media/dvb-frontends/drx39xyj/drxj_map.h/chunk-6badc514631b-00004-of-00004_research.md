## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

This chunk is a hardware register map header for the DRX39xyJ DVB frontend. It contains only preprocessor constants: register addresses, field widths, masks, reset/preset values, bit offsets, and some enumerated field values. No functions, types, includes, or executable logic are visible.

Important macro convention visible throughout:

- `FOO__A`: register address.
- `FOO__W`: register or field width in bits.
- `FOO__M`: mask, usually already positioned for the field.
- `FOO__PRE`: preset/reset/default value, also often already positioned.
- `FOO_FIELD__B`: bit offset for a subfield.
- Nested constants such as `VSB_COMM_EXEC_ACTIVE` or `VSB_TOP_COMM_MB_CTL_CTL_ON` are legal encoded values for fields.

The first visible block defines `SIO_PDR_*` pad/pin configuration registers around `0x7F002F`-`0x7F005F`. These cover media data pins `MD4`-`MD7`, I2C pins, VSYNC, SMA RX/TX, I2S clock/data, and GPIO function-select registers. The pad config fields are repetitive: `MODE`, `DRIVE`, `KEEP`, and `UIO` within 9-bit registers. Function-select registers are 2-bit selectors.

The main body defines VSB demodulator control/status registers:

- `VSB_COMM_*` and `VSB_TOP_COMM_*`: execution state, mailbox, interrupt request/status/mask/sticky-mask controls.
- `VSB_TOP_*`: acquisition/tracking gains, sync controls, system mux controls, SNR thresholds, lock status, equalizer state-machine controls, AGC controls, notch detection/sweep controls, phase-lock controls, and measurement/error counters.
- `VSB_SYSCTRL_RAM0_*` and `VSB_SYSCTRL_RAM1_*`: dense RAM-mapped parameter tables for FFE/DFE training and data lock ratios plus FIR gain pairs.
- `VSB_TCMEQ_RAM__A`, `VSB_FCPRE_RAM__A`, `VSB_EQTAP_RAM__A`: base addresses for RAM windows, with visible field definitions for 16-bit or 12-bit RAM entries.

Dependencies are implicit: this header is meant to be consumed by driver register access helpers elsewhere. The constants form the hardware ABI between the Linux frontend driver and the demodulator firmware/register interface. Code using these macros must apply the masks and preset values consistently; the header itself provides no type checking or access abstraction.

Risks and gotchas:

- This appears generated or mechanically derived; copy/paste drift would be hard to detect by review alone.
- Field masks and preset values are already shifted in many cases, so callers must not assume raw unshifted field values.
- Register widths vary from 1 to 16 bits while constants are plain integer macros.
- The chunk starts mid-file and ends at `#endif`, so include guards, license text, earlier register blocks, and helper conventions are not visible.
- Visible address gaps, such as around the SIO block, should be treated as hardware layout details or unavailable context, not errors from this chunk alone.

Study notes: read this file as a symbolic register database, not hand-written logic. The useful mental model is “block prefix + address space + field suffix.” For example, `VSB_TOP_LOCKSTATUS_*` reports lock-related state bits, while `VSB_TOP_EQSM*CTRL_*` encodes different equalizer state-machine control presets.
