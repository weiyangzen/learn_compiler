## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR4_RAWLANEAON1` and `C20_PHY_CR4_RAWLANEAON2` digital TX/RX PHY calibration, adaptation, override, and status registers.

Important symbol patterns:
- Every field has a `__SHIFT` and usually a matching `_MASK`.
- Fields are consistently 16-bit-oriented, with masks like `0xFFFFL`, `0xFF00L`, `0x00FFL`, `0xFFFEL`, `0xFFFCL`.
- Repeated banked calibration groups use `BANK_0` through `BANK_3`.
- TX DCC groups cover `MPLLA` and `MPLLB`, full/half-rate calibration values, control range, calibration done, and selected recalibration bank.
- RX DCC groups cover data, bypass, phase, full/half-rate values, IQ calibration, calibration done, and recalibration bank selection.
- RX adaptation groups expose ATT/VGA/CTLE/DFE tap values, DFE tap offsets, IQ adaptation status, reference error, and adapt-done bits.
- Override/control registers include RX/TX disable, termination, signal-detect, VREF, lane transceiver mode, high-power protection, CDR detector controls, and startup/continuous algorithm skip flags.

Dependencies are purely preprocessor-level: this chunk declares constants and includes no functions, structs, includes, or executable logic. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere in the AMD DRM/DCN code.

Integration role: these macros form the ABI-like hardware register contract between driver code and DCN 3.2.0 PHY registers. Driver logic can use them to compose, extract, or test fields without hardcoding bit positions. The repeated `RAWLANEAON1` and `RAWLANEAON2` blocks suggest per-lane or per-lane-AON register instances with near-identical layout.

Risks:
- The file is highly mechanical; copy/paste or generator errors would silently corrupt hardware programming.
- Reserved masks are present and should not be casually written unless the consuming code intentionally preserves existing reserved bits.
- Many fields share names across `RAWLANEAON1` and `RAWLANEAON2`; wrong prefix selection could target the wrong lane/register block.
- Banked fields require correct bank selection via `*_CAL_BANK_SEL`; mixing banked values and global status fields could produce misleading calibration state handling.
- The chunk begins and ends mid-file, so surrounding include guards, address definitions, and complete register coverage are not visible here.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For example, a field with shift `0x8` and mask `0xFF00L` occupies bits 15:8. Single-bit status/control fields use masks like `0x0001L`, while packed low/high or half/full values commonly split the register into lower and upper bytes.
