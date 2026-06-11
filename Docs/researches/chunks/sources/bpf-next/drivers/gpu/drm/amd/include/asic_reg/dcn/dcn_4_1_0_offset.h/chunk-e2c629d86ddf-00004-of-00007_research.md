## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated AMD DCN 4.1.0 register-offset header. It contains only preprocessor constants mapping hardware register symbolic names to register offsets plus matching `_BASE_IDX` values. The visible range covers display pipeline blocks around MPC output color processing, ABM backlight logic, OPP formatting/output, OPTC timing, DisplayPort/HDMI digital output, and part of DP2.

Important symbols are the `reg...` macros. Each register has a paired `reg..._BASE_IDX` macro, usually `3` for the early MPC/ABM blocks and `2` for OPP/OPTC/DIO blocks in this chunk. Consumers likely use these macros with AMDGPU/DC register access helpers that combine a register offset and base index to read/write MMIO fields. There are no functions, structs, enums, include directives, or conditional compilation visible here.

The file is organized by `// addressBlock:` comments. Notable visible groups include:
- `dcn_dcec_mpc_mpc_ocsc_dispdec`: MPC output muxing, denorm clamp registers, output CSC modes and coefficient registers for outputs 0-3, plus OCSC debug index/data.
- `dcn_dcec_opp_abm0..3_dispdec`: ABM/backlight PWM, ambient/user/target/current levels, ACE controls, histogram/luma statistics, sample rates, bin shift controls, result index/data, and master lock.
- `dcn_dcec_opp_dpg/fmt/oppbuf/opp_pipe/opp_pipe_crc0..3_dispdec`: display pattern generator, formatter clamp/bit-depth/dither/420/422 controls, output buffer controls, OPP pipe controls, and pipe CRC result registers.
- `dcn_dcec_opp_dscrm0..3_dispdec` and `opp_top`: DSC forward config, OPP clock and ABM top-level control.
- `dcn_dcec_optc_odm0..3_dispdec`: ODM/OPTC input global/data-format/width/clock/memory registers.
- `dcn_dcec_optc_otg0..3_dispdec`: large repeated timing generator register sets for totals, blanking, sync, triggers, status, stereo, snapshots, interrupts, CRC windows/data, global sync, DRR, p-state, and spare registers.
- `dcn_dcec_dio_dp0..2_dispdec` and `dig0..1`: DisplayPort link/video/secondary packet/MST/ALPM/symbol-count registers and HDMI/TMDS/DIG front-end/back-end/HDCP/audio/infoframe registers.

Dependencies are implicit: this header is meaningful only alongside matching bitfield/mask headers and AMD display driver code that knows the DCN 4.1.0 register layout. It is ABI/binary-tooling relevant because the numeric offsets encode the hardware MMIO contract. Any incorrect value can make the kernel program the wrong register.

Integration role: this is a low-level address map for ASIC-specific display support. Higher-level driver tables likely select this header for DCN 4.1.0 hardware and pass these macro names into generated register lists or block-specific initialization code. The repeated numbered blocks indicate hardware instances; for example `OTG0` starts at `0x1b2a`, `OTG1` at `0x1baa`, `OTG2` at `0x1c2a`, and `OTG3` at `0x1caa`.

Risks and study notes:
- This is generated-style data; manual edits are high risk and should be validated against the authoritative register database.
- Repeated instance blocks are similar but not always perfectly dense; gaps exist, so deriving offsets arithmetically without checking each macro would be unsafe.
- `_BASE_IDX` differs by subsystem in this chunk, so consumers must preserve the paired base index rather than assuming one global base.
- The chunk begins mid-file and ends mid-DP2 block, so file guards, includes, earlier register ranges, and the rest of DP2/DIG instances are not visible.
