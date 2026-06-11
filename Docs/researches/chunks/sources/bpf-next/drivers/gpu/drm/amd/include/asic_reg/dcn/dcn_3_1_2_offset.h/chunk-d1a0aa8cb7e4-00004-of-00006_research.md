## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated-style AMD DCN 3.1.2 hardware register offset header. It contains only preprocessor constants: `reg...` macros for MMIO register offsets and paired `reg..._BASE_IDX` macros that select a register base table index. There are no functions, structs, includes, or executable logic visible.

Important register groups visible here:

- `MPC_RMU1_*`: shaper LUT, RAM A/B region controls, 3D LUT mode/index/data/read-write controls, and output normalization/offset registers. These are color pipeline/register programming symbols.
- `ABM0` through `ABM3`: ambient/backlight modulation and PWM-related registers, including user/current/target ABM levels, duty cycle, ACE thresholds/slopes, luma statistics, histogram results, sample rates, and lock controls. These use `_BASE_IDX 3`.
- `DPG0` through `DPG3`, `FMT0` through `FMT3`, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE*`, and `OPP_PIPE_CRC*`: output pixel processor pattern generation, formatter, buffering, pipe control, and CRC register offsets. These use `_BASE_IDX 2`.
- `DSCRM0` through `DSCRM2`: DSC forward config offsets.
- `OPP_TOP_*` and `DC_PERFMON16_*`: OPP clock/ABM top-level control and performance counter registers.
- `ODM0` through `ODM3`: OPTC input/global/data format/width/memory configuration registers.
- `OTG0` through `OTG3`: timing generator registers for horizontal/vertical totals, sync, triggers, status, counters, CRC windows/data, interrupts, update locks, dynamic refresh rate, global sync, DSC start, and spare registers.
- `HPD0` through `HPD4`: hot-plug detect interrupt/control/filter registers.
- `DP0` and `DP1`: DisplayPort link, MSA, DPHY, secondary packet/audio, MST/MSE, DSC, ALPM, and GSP register offsets.
- `DIG0` and partial `DIG1`: digital frontend/backend, HDMI metadata/audio/infoframe/generic packet, TMDS, CRC, and related control registers. The chunk ends mid-definition at `regDIG1_TMDS_CTL2_3_GEN_CNTL`.

Integration role: this header is a hardware ABI map used by AMDGPU display code to translate symbolic register names into ASIC-specific offsets. The `_BASE_IDX` values likely drive common register access helpers that combine a base-address table entry with the offset macro.

Risks and cautions:

- These constants are hardware-contract data; incorrect offsets or base indices can program the wrong MMIO register.
- The file appears generated or table-derived, so manual edits are risky unless synchronized with the source register database.
- Repeated per-instance blocks make copy/paste errors hard to spot; instance stride patterns should be validated against the authoritative register spec.
- The visible chunk is partial: it starts after a truncated previous macro and ends inside `DIG1`, so completeness cannot be assessed from this view alone.

Study notes: read this as a symbolic register map, not business logic. The most useful way to navigate it is by display pipeline stage: color/MPC, backlight/ABM, output formatting/OPP, timing/OTG, connector hotplug/HPD, and link encoder DP/DIG.
