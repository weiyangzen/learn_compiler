# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`
- Purpose: DCN 3.0.1/Vangogh resource-pool bring-up. It defines register tables, capability defaults, per-block constructors/destructors, bandwidth hooks, and the top-level `dcn301_create_resource_pool()`.
- Important symbols/configuration: `res_cap_dcn301` fixes the hardware model at 4 pipes/OPPs/stream encoders, 4 PLLs, 3 DSCs, 1 DWB, 16 VMIDs; `debug_defaults_drv` disables several power/PP-lib paths and enables DMUB command tables; `config_defaults.enable_legacy_fast_update = true`; `plane_cap` enables ARGB/NV12/FP16/P010 and large scaling ratios.
- Dependencies: heavily reuses DCN2/DCN3 common blocks (`dpp3_construct`, `hubp3_construct`, `dcn20_opp_construct`, `dsc2_construct`, `resource_construct`), DMUB ABM, VBIOS callbacks, SMU watermark programming, DML/FPU helpers (`dcn301_fpu_*`), and IRQ/DCCG/HUBBUB implementations specialized for DCN301.
- Integration role: `dcn301_resource_construct()` wires BIOS scratch regs, clock sources, DCCG, IRQ service, hubbub, DIO, per-pipe HUBP/DPP/OPP/OTG objects, ABM, MPC, DSC, DWB/MMHUBBUB, AUX/I2C, then delegates generic audio/stream encoder creation through `resource_construct()`. It also patches the shared DML IP/SOC boxes and sets watermark ranges via SMU.
- Risks: extensive hardcoded caps and chip-specific conditionals (`DEVICE_ID_VGH_1435`, Vangogh-only bounding-box check); manual cleanup is error-prone; `dal_irq_service_destroy()` is called inside a per-pipe loop in teardown; the code mutates global `dcn3_01_ip`/`dcn3_01_soc`, so initialization order and reuse matter.
- Study notes: the fused-pipe handling (`read_pipe_fuses()`, `j` compacted pipe index) is central to understanding how logical pipes map onto physical instances. Compare this file with DCN302/303 for the non-HPO generation baseline.
