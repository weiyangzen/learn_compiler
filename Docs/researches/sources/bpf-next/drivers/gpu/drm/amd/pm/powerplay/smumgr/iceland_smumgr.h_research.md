# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.h

Source group: `group-001595-2a1f4ab43e92`
Grouped report: `Docs/researches/groups/group-001595-2a1f4ab43e92_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.h`
- Purpose: declares Iceland-specific backend storage and helper data models used by `iceland_smumgr.c`.
- Important symbols: `struct iceland_pt_defaults` is richer than Fiji’s and includes BAPM gradients plus full `bapmti_r`/`bapmti_rc` matrices. `struct iceland_mc_reg_entry` and `struct iceland_mc_reg_table` model BIOS-derived memory-controller timing/register data before it is packed into `SMU71_Discrete_MCRegisters`. `struct iceland_smumgr` aggregates all firmware-facing images and the translated MC table.
- Dependencies: anchored to `smu7_smumgr.h`, `smu71_discrete.h`, and `pp_endian.h`; the array sizes are ABI-driven by firmware constants such as `SMU71_DISCRETE_MC_REGISTER_ARRAY_SIZE` and `MAX_AC_TIMING_ENTRIES`.
- Integration role: this header defines the persistent per-device cache for everything Iceland uploads into SMC SRAM, including DPM state, PM fuses, ULV data, and MC register tables.
- Risks: the MC table structures encode register addresses, validity flags, and timing rows in fixed-size arrays; any mismatch with firmware or BIOS table expectations would be hard to detect and would corrupt low-level memory timing programming.
- Study notes: unlike Fiji’s simpler backend, Iceland keeps both the final SMC MC-register image (`mc_regs`) and an intermediate normalized table (`mc_reg_table`), which explains the extra translation/upload steps in the C file.
