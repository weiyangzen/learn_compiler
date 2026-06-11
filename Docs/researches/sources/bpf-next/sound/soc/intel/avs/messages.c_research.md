# Research: sources/bpf-next/sound/soc/intel/avs/messages.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/messages.c`
- Purpose: implements most AVS firmware IPC request helpers, translating driver actions into packed global/module messages plus payloads.
- Important symbols: `AVS_CL_TIMEOUT_MS` for long code-loading operations; `__avs_ipc_set_large_config()` and `avs_ipc_set_large_config()` split oversized payloads into `AVS_MAILBOX_SIZE` chunks; `avs_ipc_get_large_config()` allocates reply buffers for large-config fetches.
- Configuration/data handling: pipeline/module lifecycle (`avs_ipc_create_pipeline`, `avs_ipc_init_instance`, `avs_ipc_bind`), power (`avs_ipc_set_dx`, `avs_ipc_set_d0ix`), firmware/hardware TLV config parsing (`avs_ipc_get_fw_config`, `avs_ipc_get_hw_config`), and runtime params for copier/peakvol/probe modules.
- Dependencies: relies on `messages.h` bitfield layouts and many lower-level transport hooks from elsewhere such as `avs_dsp_send_msg*()`, `avs_dsp_send_rom_msg()`, `avs_dsp_send_pm_msg()`, `avs_get_module_id()`, and kernel allocators.
- Integration role: this is the core firmware-command surface used by path creation, PCM, probe extraction, power management, and base-firmware setup code.
- Risks/study notes: TLV parsing trusts `tlv->length` and iterates until payload end without explicit per-entry bounds validation; several getters return ownership of allocated reply buffers to callers; `avs_ipc_set_fw_config()` uses variadic TLV packing and silently truncates to `-ERANGE` when mailbox space is exceeded; `CONFIG_DEBUG_FS` adds probe/log/system-time control paths.
