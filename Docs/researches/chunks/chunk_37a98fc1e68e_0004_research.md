# Chunk Research: chunk_37a98fc1e68e_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 7887-10419

## Scope

This chunk is a generated AMD DCN 2.1 register offset header segment. It contains preprocessor constants only: one `mm...` macro for each MMIO register offset and, normally, a paired `mm..._BASE_IDX` macro selecting the MMIO base segment used by display register access helpers. There are no functions, structs, enums, executable branches, or in-file initialization side effects.

Within this range there are 2,421 `#define` lines: 1,211 register offset macros and 1,210 base-index macros. All base-index values visible in this chunk are `2`. The apparent one-macro imbalance is because the chunk starts at `mmODM3_OPTC_MEMORY_CONFIG`; its preceding ODM3 definitions and one paired context line are in the previous chunk.

## APIs And Exposed Constants

The exposed API is the macro namespace consumed by AMD display code after including `dcn/dcn_2_1_0_offset.h`. Local consumers found in the tree include DCN 2.1 resource, IRQ, GPIO translation/factory, and DMUB code. Register access macros in files such as `drivers/gpu/drm/amd/display/dc/dm_services.h` and `drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c` use these constants by token-pasting register names and adding `DCE_BASE.instance[0].segment[reg##_BASE_IDX]`.

Main macro groups in this chunk:

- Partial ODM3 tail at lines 7887-7890: `mmODM3_OPTC_MEMORY_CONFIG` and `mmODM3_OPTC_INPUT_SPARE_REGISTER`.
- Complete ODM4 and ODM5 OPTC input blocks at lines 7893-7930: data source, data format, bytes per pixel, width, input clock, memory config, and spare register offsets.
- OTG0 through OTG5 timing-generator blocks at lines 7933-9214. Each instance has 105 register offsets with matching suffixes.
- OPTC miscellaneous and perf-monitor blocks at lines 9217-9256: DWB source select, GSL source select, global control/status fields, `OPTC_INPUT_MUX_CONTROL`, spare register, and `DC_PERFMON17_*`.
- DIO I2C and DIO miscellaneous blocks at lines 9259-9364: DDC/I2C control, arbitration, interrupt, status, speed/setup, transactions, scratch registers, memory power, clock, reset, PSP/generic interrupt registers.
- HPD0 through HPD4 blocks at lines 9367-9434. Each has status, control, RX interrupt timer, filter, and toggle filter offsets.
- DIO perf-monitor block at lines 9437-9456: `DC_PERFMON18_*`.
- DP AUX0 through AUX4 blocks at lines 9459-9666. Each has AUX control, software control/status/data, link-service status/data, DPHY TX/RX controls/status, GTC sync controls/status, and PHY wake control.
- DIG0 and DIG1 encoder blocks at lines 9669-9846 and 9999-10176. These include HDMI, AFMT audio/infoframe/generic-packet, TMDS, lane, backend, and disable controls.
- DP0 and DP1 main-link blocks at lines 9849-9996 and 10179-10326. These include link control, pixel format, MSA/MSO, video stream, DPHY training/scrambling/CRC, secondary data packets, MSE/SAT, DSC, metadata, and ALPM registers.
- Partial DIG2 block at lines 10329-10419. This chunk includes its front-end, HDMI packet/control/status, AFMT ISRC/MPEG/generic registers through `mmDIG2_HDMI_GENERIC_PACKET_CONTROL1`; the rest of DIG2 continues in the next chunk.

## Control Flow

There is no runtime control flow in this range. The effective control flow is compile-time symbol resolution:

1. A DCN 2.1 source file includes this header.
2. Higher-level register-list macros or direct `REG_READ`/`REG_WRITE` style helpers reference a macro such as `mmOTG0_OTG_H_TOTAL`.
3. The helper also references the paired base macro such as `mmOTG0_OTG_H_TOTAL_BASE_IDX`.
4. The final MMIO address is calculated by combining the register offset, the display base segment selected by `_BASE_IDX`, and any instance offset required by the caller.

The repeated OTG, AUX, HPD, DIG, and DP blocks imply driver control flow outside this header: call sites select an instance and then use the same register suffix pattern for that instance. This header only supplies the per-instance concrete addresses.

## State Model

The chunk does not allocate or mutate software state. It defines symbolic addresses for hardware state in DCN 2.1 display blocks:

- ODM/OPTC input state for output data muxing and formatting.
- OTG timing state for horizontal/vertical totals, blanking, sync, triggers, stereo, frame counters, update locks, CRC windows/results, global sync lock, dynamic refresh rate, request control, DSC start, pipe update status, and spare state.
- DIO I2C/AUX/HPD state for display detection, DDC/EDID, AUX transactions, interrupts, hotplug filtering, PHY wake, and GTC sync status.
- DIG/HDMI/AFMT/TMDS state for digital encoder setup, HDMI infoframes and audio packets, generic metadata packets, CRC/ramp/audio status, backend enable, lane enable, and forced disable.
- DP main-link state for link framing, training pattern selection, DPHY symbols/scrambling/CRC, MSA timing, multi-stream transport scheduling/allocation, DSC, metadata, and panel self-refresh/ALPM control.
- Perf-monitor state for OPTC and DIO display performance counters.

Because these are MMIO offsets, correctness depends on the matching ASIC generation and the correct base segment array. A macro value is not a self-contained physical address.

## Dependencies

Direct compile-time dependencies are minimal: this header uses only `#define` directives and does not include other files in this chunk.

External dependencies visible from usage patterns:

- AMD display register access infrastructure, especially `DCE_BASE.instance[0].segment[...]` and macros that combine `mm...` with `mm..._BASE_IDX`.
- DCN 2.1-specific drivers that include this file, including resource construction, IRQ service, GPIO translation/factory, and DMUB support.
- Companion generated headers for the same ASIC generation, especially mask/shift headers, which give bitfield meanings for the register offsets defined here.
- Adjacent DCN generation offset headers. Names are often shared across DCN 1.x, 2.x, and 3.x, but offsets and block availability can differ, so consumers must include the generation-correct header.

## Address-Block Inventory

Important address blocks and ranges visible in this chunk:

- `dce_dc_optc_odm4_dispdec`, base `0x100`, lines 7895-7909, 8 registers, `0x1b0a`-`0x1b11`.
- `dce_dc_optc_odm5_dispdec`, base `0x140`, lines 7915-7929, 8 registers, `0x1b1a`-`0x1b21`.
- `dce_dc_optc_otg0_dispdec` through `dce_dc_optc_otg5_dispdec`, bases `0x0`, `0x200`, `0x400`, `0x600`, `0x800`, `0xa00`, each 105 registers.
- `dce_dc_optc_optc_misc_dispdec`, base `0x0`, lines 9219-9233, 8 registers.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`, base `0x79a8`, lines 9239-9255, 9 registers.
- `dce_dc_dio_dout_i2c_dispdec`, base `0x0`, lines 9261-9311, 26 registers.
- `dce_dc_dio_dio_misc_dispdec`, base `0x0`, lines 9317-9363, 24 registers.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`, bases `0x0`, `0x20`, `0x40`, `0x60`, `0x80`, each 5 registers.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`, base `0x7d10`, lines 9439-9455, 9 registers.
- `dce_dc_dio_dp_aux0_dispdec` through `dce_dc_dio_dp_aux4_dispdec`, bases `0x0`, `0x70`, `0xe0`, `0x150`, `0x1c0`, each 19 registers.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec`, bases `0x0` and `0x400`, each 88 registers.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec`, bases `0x0` and `0x400`, each 73 registers.
- `dce_dc_dio_dig2_dispdec`, base `0x800`, starts at line 10329 and is only partially covered here.

## Risks And Maintenance Notes

- Generated-header risk: hand edits to these offsets are high risk because register names, offsets, and `_BASE_IDX` values must remain synchronized with ASIC register definitions and companion mask/shift headers.
- Chunk-boundary risk: this report range starts inside the ODM3 block and ends inside the DIG2 block. Any per-block merged analysis must combine adjacent chunks before making completeness claims about ODM3 or DIG2.
- Pairing risk: most consumers expect every `mm...` offset macro to have a corresponding `mm..._BASE_IDX` macro. Missing, renamed, or mismatched pairs break token-pasted register-access macros at compile time or, worse, direct-address calculations at runtime.
- Instance-pattern risk: OTG, AUX, HPD, DIG, and DP instances are highly repetitive but not interchangeable across all generations. Copying offsets between DCN versions can silently target the wrong register.
- Base-index risk: all visible `_BASE_IDX` values are `2`, but earlier and later portions of the same file use other base indices. Consumers must not assume one global base index for all DCN 2.1 registers.
- Hardware-side-effect risk: many defined registers are control/status MMIO registers for timing, interrupts, AUX/I2C transactions, link training, audio packets, CRC, and power management. The header is inert, but incorrect use of these constants can affect live display hardware.

## Unresolved Cross-Chunk References

- Lines before 7887 contain the beginning of `dce_dc_optc_odm3_dispdec`; only the final two ODM3 registers are visible here.
- Lines after 10419 contain the remainder of `dce_dc_dio_dig2_dispdec`, including DIG2 audio clock regeneration/status and later AFMT/backend/TMDS-style registers.
- Companion mask/shift headers for `dcn_2_1_0` are needed to interpret individual bitfields; this chunk gives offsets only.
- Higher-level register tables in DCN 2.1 display code determine which of these macros are grouped into hardware IP structs and which are unused on a given ASIC configuration.
