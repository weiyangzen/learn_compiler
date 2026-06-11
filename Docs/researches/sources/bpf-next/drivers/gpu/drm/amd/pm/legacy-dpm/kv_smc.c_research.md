# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_smc.c

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_smc.c`
- Purpose: low-level KV SMU transport helpers for sending PPSMC messages and reading/writing SMC SRAM.
- Important symbols/configuration: `amdgpu_kv_notify_message_to_smu()` writes `mmSMC_MESSAGE_0` and polls `mmSMC_RESP_0`; `amdgpu_kv_send_msg_to_smc_with_parameter()` stages `mmSMC_MSG_ARG_0`; `kv_set_smc_sram_address()` validates alignment/range and sets indirect addressing; `amdgpu_kv_copy_bytes_to_smc()` performs endian-aware, partial-word-safe SRAM writes.
- Dependencies: register definitions from `cikd.h` and SMU headers; message IDs from `ppsmc.h`; timeout behavior depends on `adev->usec_timeout`.
- Integration role: all higher-level KV power-management code goes through these helpers when programming firmware-resident DPM tables or issuing state-change commands.
- Risks: response handling treats `0xFF` and `0xFE` as generic `-EINVAL` and otherwise accepts nonzero `tmp == 1` only; no explicit locking around shared SMC accesses; `amdgpu_kv_copy_bytes_to_smc()` is correctness-critical because SMU SRAM is treated as big-endian and requires read-modify-write for unaligned tails.
- Study notes: this file is the best place to understand the firmware ABI boundary. The message path is simple; the SRAM copy helper is the subtle part.
