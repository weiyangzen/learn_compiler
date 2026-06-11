# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c`
- Purpose: low-level SMC SRAM/register access helpers for SI-era firmware loading and messaging.
- Important symbols/configuration: `si_set_smc_sram_address()` validates alignment/bounds; `amdgpu_si_copy_bytes_to_smc()` writes BE-formatted SRAM contents with a final RMW path for trailing bytes; `amdgpu_si_send_msg_to_smc()` uses per-message timeouts; `amdgpu_si_load_smc_ucode()` streams aligned firmware into SMC SRAM with auto-increment enabled.
- Dependencies: uses `amdgpu_device`, firmware headers from `amdgpu_ucode.h`, message/result enums from `ppsmc.h`, and SI/SMU register macros from generated `*_d.h` and `*_sh_mask.h` headers.
- Integration role: this is the bridge between firmware blobs in `adev->pm.fw`, kernel PM code, and the SMC microcontroller. Higher-level DPM code depends on these helpers to boot the SMC, send control messages, and poke table entries.
- Risks: address/size validation is strict and alignment-sensitive. The code assumes SMC address space is big-endian and firmware size is 4-byte aligned. `amdgpu_si_program_jump_on_start()` passes `sizeof(data)+1` as the limit, which is intentionally tiny and worth double-checking when reasoning about safety.
- Study notes: the locking discipline is important: SRAM indirect access is serialized with `adev->reg.smc.lock`. Timeout behavior in `send_msg` is a good place to study firmware latency expectations.
