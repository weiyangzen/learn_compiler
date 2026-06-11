## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

This chunk is a generated-style hardware register map for the `drx39xyj` DVB frontend driver. It contains only preprocessor constants, not executable logic. The symbols encode register addresses, bit widths, bit masks, reset/preset values, bit offsets, and named enum-like field values for multiple demodulator/control blocks.

Important naming pattern:

- `*_A`: register or RAM address.
- `*_W`: field width in bits.
- `*_M`: mask value.
- `*_PRE`: preset/default value.
- `*__B`: bit offset for subfields.
- Plain suffix values such as `*_STOP`, `*_ACTIVE`, `*_QAM64`, `*_ENABLE`: symbolic field values already shifted/masked for direct register composition.

Major visible blocks:

- `ORX_EQU_*`: equalizer control, interrupts, feed-forward/filter coefficients, feedback filter coefficients, error/MER reporting, and sync length.
- `ORX_DDC_*`: digital down-converter control, differential decoding/map settings, offset/phase control.
- `ORX_CON_*`: control-loop parameters for carrier phase, timing, kernel/reset bits, loop gains, delays, and thresholds.
- `ORX_NSU_*`: analog/tuner-side standby, LO frequency/mode/power, RF/IF/BPF gain, and bit-swap controls.
- `QAM_*`: QAM demodulator subsystem, including top-level annex/constellation selection, equalizer tap RAM/registers, slicer, decision quality, lock carrier, Viterbi decoder, and sync control.
- `SCU_*`: system/control-unit state, low/high RAM bases, AGC/FEC/ATV/ORX shared RAM locations and state values.

Integration role: this header is likely consumed by register read/write helper code elsewhere in the driver. The constants provide the ABI between driver software and demodulator firmware/hardware register layout. The register address spaces are clearly segmented, e.g. `ORX_*` around `0x2030000`-`0x23F0010`, `QAM_*` around `0x1400000`-`0x14A0000`, and `SCU_*` around `0x800000`/`0x831E96+`.

Dependencies are implicit: code using this file must know how to apply masks and shifted values correctly, and how to access the device register/RAM address space. The chunk itself has no includes, types, functions, structs, or build conditionals visible.

Risks and caveats:

- This is a partial chunk: it begins mid-symbol near `RX_FWP_IQM_FRQ_W__M` and ends with a truncated `SCU_RAM_ORX_TARGET_MOD...`, so file guards, comments, generation provenance, and surrounding definitions are unavailable.
- Many values are hardware-sensitive magic constants. Incorrect edits can silently break tuning, lock acquisition, AGC, equalization, or firmware communication.
- Some named values share numeric encodings depending on silicon variant or mode, e.g. several `A1_*` and `A2_*` standby meanings under `ORX_NSU_AOX_STDBY_W_*`.
- Several repeated tap tables are contiguous and patterned; off-by-one address or preset changes would be easy to miss in review.
- Masks appear to be field-positioned in some cases, not raw unshifted masks, so consumers must not blindly shift already shifted symbolic values.

Study notes:

- Treat this as a register specification, not business logic.
- When tracing behavior, search for specific `*_A` or symbolic values in driver code to find actual access paths.
- For QAM behavior, start with `QAM_TOP_ANNEX`, `QAM_TOP_CONSTELLATION`, `QAM_LC_*`, `QAM_DQ_*`, `QAM_VD_*`, and `QAM_SY_*`.
- For ORX behavior, focus on `ORX_EQU_*`, `ORX_DDC_*`, `ORX_CON_*`, and `SCU_RAM_ORX_*` state/lock symbols.
- For AGC/FEC status, the `SCU_RAM_AGC_*` and `SCU_RAM_FEC_*` addresses are the visible RAM-backed interface points.
