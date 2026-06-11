## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nvd.h`
Purpose: central PM4/Navi packet header defining command packet formats, opcodes, and bitfield encoders used to build GPU command streams.

Important symbols/configuration: `PACKET0/2/3`, `CP_PACKET_GET_*` decoders, and a very large opcode/field catalog for `PACKET3_*` commands such as `WRITE_DATA`, `WAIT_REG_MEM`, `INDIRECT_BUFFER`, `COPY_DATA`, `EVENT_WRITE`, `RELEASE_MEM`, `ACQUIRE_MEM`, and register-set ranges like `PACKET3_SET_SH_REG_START/END`. The macros encode raw register protocol details, including address shifting, cache policy, temporal hints, VMID, and interrupt modes.

Dependencies/integration: pure macro header, but it assumes the usual AMD register-field helpers exist (`REG_SET`, `REG_SET_FIELD`). It is ABI-relevant because every caller emits hardware-facing DWORD layouts from these definitions.

Risks/study notes: duplicated semantic fields appear with both legacy and newer naming styles; mistakes in shift/mask selection would silently generate bad command streams. Some macros share opcodes (`PACKET3_INDIRECT_BUFFER` and `PACKET3_COND_INDIRECT_BUFFER` both `0x3F`), so correctness depends on packet payload interpretation outside this file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_gfx_if.h`
Purpose: wire-format contract for the PSP/GFX mailbox and ring-buffer interface, including command IDs, command payload structs, response structs, and ring frame layout.

Important symbols/configuration: control-register masks (`GFX_CMD_*_MASK`), register command IDs (`enum psp_gfx_crtl_cmd_id`), ring command IDs (`enum psp_gfx_cmd_id`), firmware type enum `psp_gfx_fw_type`, and fixed-size layout types like `struct psp_gfx_cmd_resp` (1024 bytes), `struct psp_gfx_resp` (96 bytes), and `struct psp_gfx_rb_frame` (64 bytes). Comments repeatedly state that “physical” addresses are actually GPU virtual addresses and many must be 4 KB aligned.

Dependencies/integration: included by PSP implementation code and any producer/consumer of GPCOM/RBI buffers. This is protocol/ABI sensitive: field ordering, reserved regions, and union sizing matter for PSP firmware interoperability.

Risks/study notes: the interface mixes bitfields, unions, and hardcoded total-size comments, so compiler layout assumptions are important. The large `psp_gfx_fw_type` enum is versioned by comments rather than namespaces, making forward/backward compatibility easy to mis-handle if host code assumes contiguous support.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`
Purpose: PSP v10 backend that populates `psp_context->funcs` with microcode and ring-management routines for this IP generation.

Important symbols/configuration: `psp_v10_0_init_microcode()` loads ASD and TA firmware via the generic helpers and contains a device-specific secure-display disable quirk for GC `9.1.0`, PCI revision `0xa1`, and firmware version threshold `0x27000008`. Ring creation/destruction uses `mmMP0_SMN_C2PMSG_{64,67,69,70,71}` and waits on `MBOX_TOS_RESP_FLAG`.

Dependencies/integration: depends on generic PSP services from `amdgpu_psp.h` (`psp_init_*_microcode`, `psp_wait_for`) plus SOC15 register accessors. It plugs into higher-level PSP orchestration entirely through `struct psp_funcs`.

Risks/study notes: `ring_type` is ignored by `psp_v10_0_ring_stop()` and destroy always tears down `km_ring`, so multi-ring evolution would need care. The mode1 reset hook is a stub returning `-EINVAL`, so callers must tolerate unsupported reset on this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.h`
Purpose: tiny declaration header for the v10 PSP backend.

Important symbols/configuration: only exposes `psp_v10_0_set_psp_funcs(struct psp_context *psp)` and includes `amdgpu_psp.h`.

Dependencies/integration: compile-time entry point for whatever IP-selection logic chooses the v10 backend.

Risks/study notes: no local constants or version guards here; all behavioral detail lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c`
Purpose: fuller PSP v11 backend covering microcode selection, bootloader loading, ring management, memory training, USB-PD firmware operations, and wait/health helpers.

Important symbols/configuration: `psp_v11_0_init_microcode()` switches on MP0 IP versions and chooses among `sos`, `asd`, `ta`, and `toc` loading, with several families forcing secure-display size to zero. `psp_v11_0_wait_for_bootloader()` and `psp_v11_wait_for_tos_unload()` handle reset/S3/S4 paths; `psp_v11_0_memory_training()` performs long/short training orchestration and preserves the bottom of visible VRAM during long training. USB-PD flows use `C2PMSG_35/36`, `GFX_CMD_USB_PD_USE_LFB`, and a 240-second polling limit.

Dependencies/integration: depends heavily on generic PSP bootloader commands (`PSP_BL__*`), `amdgpu_device_vram_access`, `drm_dev_enter`, and SR-IOV detection. The exported `psp_funcs` is one of the richer implementations in this subset.

Risks/study notes: a lot of logic is hardware-state sensitive and timeout based; failures can stem from stale sign-of-life registers, visible VRAM assumptions, or SR-IOV mailbox differences. The bootloader load helper early-outs if sOS is alive, so reload semantics are intentionally minimal.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0.h`
Purpose: declaration header for the PSP v11 backend.

Important symbols/configuration: only `psp_v11_0_set_psp_funcs()`.

Dependencies/integration: pulled in by PSP IP-dispatch code.

Risks/study notes: no local metadata; version behavior is entirely in `psp_v11_0.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0_8.c`
Purpose: specialized PSP backend variant for MP 11.0.8 that only implements ring operations.

Important symbols/configuration: `psp_v11_0_8_ring_{create,stop,destroy,get_wptr,set_wptr}` mirror the v11 patterns, branching on `amdgpu_sriov_vf()` and using `C2PMSG_101/102/103` for VF vs `64/67/69/70/71` for bare metal.

Dependencies/integration: depends on common mailbox constants like `GFX_CTRL_CMD_ID_DESTROY_GPCOM_RING` from the PSP interface header and generic wait/register helpers. The exported `psp_funcs` intentionally omits bootloader and microcode hooks.

Risks/study notes: this file is mostly duplication of common ring code with small register-set differences, so drift from the main v11 backend is a maintenance risk. For SR-IOV, unlike some other variants, write-pointer shadowing is not cached in `km_ring.ring_wptr`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0_8.h`
Purpose: declaration header for the v11.0.8 PSP ring backend.

Important symbols/configuration: `psp_v11_0_8_set_psp_funcs()`.

Dependencies/integration: compile-time hook only.

Risks/study notes: none beyond ensuring the correct backend is selected elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c`
Purpose: PSP v12 backend for Renoir/Green Sardine era parts, covering microcode init, bootloader sysdrv/sOS loading, ring operations, and mode1 reset.

Important symbols/configuration: microcode init only loads ASD and TA, then disables secure display except on Renoir APUs. Bootloader sysdrv/sOS loads use raw command values `1 << 16` and `2 << 16` rather than named `PSP_BL__*` enums. Mode1 reset waits for ready on `C2PMSG_64`, sends `GFX_CTRL_CMD_ID_MODE1_RST`, then verifies completion via `C2PMSG_33`.

Dependencies/integration: uses generic PSP helpers but is simpler than v11/v13. `psp_funcs` exposes no memory-training or USB-PD hooks.

Risks/study notes: mixing raw bootloader command encodings with named enums elsewhere makes comparison harder. Ring creation lacks the extra `mdelay(20)` used in many sibling backends, so timing assumptions differ here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v12_0.h`
Purpose: declaration header for the PSP v12 backend.

Important symbols/configuration: `psp_v12_0_set_psp_funcs()` only.

Dependencies/integration: selected by PSP IP-version dispatch.

Risks/study notes: header is purely declarative.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.c`
Purpose: major PSP backend for v13/v14-compatible generations, adding broad bootloader component loading, memory training, USB-PD, SPI ROM update/dump, RAS capability queries, reload heuristics, and no-ring register programming.

Important symbols/configuration: `psp_v13_0_init_microcode()` switches among `sos` and `toc` boot flows by MP0 version; `psp_v13_0_wait_for_bootloader_steady_state()` adds VMBX-ready sequencing for newer sub-IPs; `psp_v13_0_bootloader_load_component()` is the common loader for KDB/SPL/sys/soc/intf/dbg/ras/spdm drivers. Additional hooks include `psp_v13_0_exec_spi_cmd()`, `psp_v13_0_update_spirom()`, `psp_v13_0_get_ras_capability()`, `psp_v13_0_is_aux_sos_load_required()`, and `psp_v13_0_is_reload_needed()`.

Dependencies/integration: integrates with `amdgpu_ras`, VRAM access helpers, SR-IOV checks, and firmware metadata stored in `psp_context`. It is the most feature-complete `psp_funcs` table in this subset.

Risks/study notes: behavior varies heavily by IP sub-version, often inline in conditionals rather than table-driven data, so new revisions are easy to miss. SPI and bootloader code assumes exact mailbox semantics; any register/protocol mismatch would fail late with only timeout/status breadcrumbs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.h`
Purpose: declaration header for the PSP v13 backend plus one timeout constant.

Important symbols/configuration: `PSP_SPIROM_UPDATE_TIMEOUT` is set to 60 seconds, and `psp_v13_0_set_psp_funcs()` is declared.

Dependencies/integration: timeout is consumed by the SPI ROM update path in `psp_v13_0.c`.

Risks/study notes: the timeout is part of operational behavior, not just compile-time decoration.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0_4.c`
Purpose: narrower PSP backend for IP `13.0.4`, mostly a trimmed variant of the generic v13 implementation.

Important symbols/configuration: microcode init only accepts `IP_VERSION(13, 0, 4)` and loads TOC plus TA. Bootloader helpers cover KDB/SPL/sys/soc/intf/dbg/sOS; ring management follows the familiar SR-IOV vs non-SR-IOV mailbox split.

Dependencies/integration: relies on the same generic PSP bootloader helpers and mailbox protocol, but exposes a smaller `psp_funcs` surface than `psp_v13_0.c`.

Risks/study notes: duplication is high and feature coverage is lower, so readers should treat this as an IP-specific fork rather than a full superset. `psp_v13_0_4_bootloader_load_spl()` uses `psp->kdb` as the source buffer, matching v13.0.c’s pattern and worth double-checking when tracing SPL semantics.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0_4.h`
Purpose: declaration header for the v13.0.4 PSP backend.

Important symbols/configuration: `psp_v13_0_4_set_psp_funcs()` only.

Dependencies/integration: used by backend selection code.

Risks/study notes: no extra constants or protocol surface.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.c`
Purpose: PSP v14 backend with sOS/TOC microcode init, component bootloading, ring management, memory training, USB-PD support, and SPI ROM update support.

Important symbols/configuration: uses `regMPASP_SMN_*` registers rather than prior `regMP0_SMN_*` naming; `psp_v14_0_bootloader_load_dbg_drv()` maps `dbg_drv` to `PSP_BL__LOAD_HADDRV`, signaling a renamed PSP-side component. It also defines local mailbox constants for SPI update commands and reuses the familiar long/short memory training flow.

Dependencies/integration: structurally similar to the v13 backend but adapted to the MPASP register namespace and a slightly smaller function table. `psp_funcs` exposes `update_spirom` and `vbflash_stat` but not dump/reload/RAS helpers.

Risks/study notes: `psp_v14_0_exec_spi_cmd()` computes a special timeout path for update-image commands, but then immediately performs a second generic `psp_wait_for()` unconditionally; that double-wait pattern is notable when debugging perceived stalls. Like sibling files, logic is register-protocol heavy and hard to validate without hardware traces.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.h`
Purpose: declaration header for the PSP v14 backend.

Important symbols/configuration: `PSP_SPIROM_UPDATE_TIMEOUT` and `psp_v14_0_set_psp_funcs()`.

Dependencies/integration: timeout feeds the SPI update path.

Risks/study notes: minimal surface, but the timeout is operationally significant.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0.c`
Purpose: early PSP v15 backend for IP 15.0.0, limited to TOC+TA microcode init and ring operations.

Important symbols/configuration: microcode init only loads TOC and TA. Non-SR-IOV ring paths use `regMPASP_PCRU1_MPASP_C2PMSG_*` registers instead of the older direct MPASP namespace, while VF paths still use `regMPASP_SMN_C2PMSG_*`.

Dependencies/integration: plugs into `psp_funcs` with a small surface area and depends on the same mailbox protocol constants as earlier generations.

Risks/study notes: the header guard/function names are `*_0_*`, but the filename is `psp_v15_0.c`; mapping file/module identity needs care. This backend omits bootloader hooks entirely, suggesting either a different initialization path elsewhere or intentionally reduced visible scope.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0.h`
Purpose: declaration header for the v15.0.0 PSP backend.

Important symbols/configuration: declares `psp_v15_0_0_set_psp_funcs()`; include guard is also versioned `__PSP_V15_0_0_H__`.

Dependencies/integration: naming matches the function in the `.c` file, not the filename.

Risks/study notes: the file/function/version naming mismatch is a small navigational hazard.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0_8.c`
Purpose: PSP v15.0.8 backend with TOC-only microcode init, ring ops, RAS capability query, and firmware-type mapping for PSP upload commands.

Important symbols/configuration: `psp_v15_0_8_get_ras_capability()` reads `regMPASP_SMN_C2PMSG_127` into `adev->ras_hw_enabled` and `con->poison_supported`. `psp_v15_0_8_get_fw_type()` maps many `AMDGPU_UCODE_ID_*` values to `enum psp_gfx_fw_type`, including SDMA, RS64 MES/KIQ/MEC, RLC, VCN, IMU, UMSCH, PPTABLE, and `P2S_TABLE`.

Dependencies/integration: this is the first PSP backend here that explicitly translates generic AMDGPU firmware IDs into PSP GFX firmware protocol IDs, so it likely supports a newer firmware loading path. It depends on `psp_gfx_if.h` definitions indirectly through `amdgpu_psp.h`.

Risks/study notes: the mapping function is ABI-sensitive; missing or wrong enum translations would break firmware loading silently or with late PSP errors. Unsupported IDs return `-EINVAL`, so callers must be prepared for partial coverage.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0_8.h`
Purpose: declaration header for the v15.0.8 PSP backend.

Important symbols/configuration: `psp_v15_0_8_set_psp_funcs()` only.

Dependencies/integration: hook for backend selection.

Risks/study notes: no local configuration.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c`
Purpose: older PSP v3.1 backend for Vega-era hardware, covering SOS/ASD microcode, bootloader sysdrv/sOS loading, ring lifecycle, interrupt-handler rerouting, SMU reload quirk, and mode1 reset.

Important symbols/configuration: `psp_v3_1_reroute_ih()` programs `IH_CLIENT_CFG_DATA` through `GFX_CTRL_CMD_ID_GBR_IH_SET` to reroute VMC and UMC interrupts before ring creation. SR-IOV uses a shadowed `ring_wptr`, and `psp_v3_1_smu_reload_quirk()` inspects `smnMP1_FIRMWARE_FLAGS` for `INTERRUPTS_ENABLED`. Mode1 reset waits on `C2PMSG_64`, triggers `GFX_CTRL_CMD_ID_MODE1_RST`, then checks `C2PMSG_33`.

Dependencies/integration: uses older MP 9.0 register headers and generic PSP helpers. It still exports a modern `psp_funcs` table, but the behavior is more generation-specific than later backends.

Risks/study notes: interrupt rerouting is side-effectful global setup, so failures there could look unrelated to ring bring-up. The file mixes named bootloader commands with direct mailbox value tests, reflecting older protocol conventions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.h`
Purpose: declaration/config header for the PSP v3.1 backend.

Important symbols/configuration: exposes alignment-related constants `PSP_DIRECTORY_TABLE_ENTRIES`, `PSP_BINARY_ALIGNMENT`, `PSP_BOOTLOADER_1_MEG_ALIGNMENT`, and `PSP_BOOTLOADER_8_MEM_ALIGNMENT`, plus `psp_v3_1_set_psp_funcs()`.

Dependencies/integration: these constants likely inform firmware layout and bootloader buffer allocation in code not shown.

Risks/study notes: unlike later version headers, this one carries actual sizing/alignment policy, so it is more than a pure declaration file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_common.h`
Purpose: shared SDMA cache-policy enums.

Important symbols/configuration: `enum sdma_utcl2_cache_read_policy` and `enum sdma_utcl2_cache_write_policy` define L2 read/write behaviors and default aliases (`NOA` for reads, `BYPASS` for writes).

Dependencies/integration: intended for SDMA packet builders and command emitters that need stable symbolic cache-policy values.

Risks/study notes: simple header, but the chosen defaults are semantic decisions that affect coherency/performance if reused broadly.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c`
Purpose: full SDMA v2.4 IP block implementation for VI/Topaz-class hardware, including firmware loading, engine start/stop, ring ops, IB emission, VM PTE updates, IRQ handling, test paths, and buffer-copy/fill helpers.

Important symbols/configuration: firmware names are `topaz_sdma.bin` and `topaz_sdma1.bin`; `sdma_offsets[]` maps instance-local register spaces. Key subsystems are `sdma_v2_4_init_microcode()`, `sdma_v2_4_start()/gfx_resume()`, ring emit helpers (`emit_ib`, `emit_fence`, `emit_hdp_flush`, `emit_pipeline_sync`, `emit_vm_flush`, `emit_wreg`), VM PTE helpers (`copy_pte`, `write_pte`, `set_pte_pde`), and IRQ plumbing for trap/illegal-instruction events. The ring function table marks `secure_submission_supported = true`, uses 16-DW alignment, and supports burst NOPs when firmware feature version >= 20.

Dependencies/integration: integrates deeply with core AMDGPU abstractions: `amdgpu_ip_block_version`, `amdgpu_ring`, `amdgpu_ib`, `amdgpu_irq_src`, writeback slots, scheduler faulting, and VM/TLB helpers. It also programs “golden” register sequences for Topaz and exposes SDMA as the memory-manager buffer engine.

Risks/study notes: compute/RLC queue support is stubbed (`/* XXX todo */`), so this file is primarily the gfx SDMA path. There is heavy dependence on exact packet encodings from `iceland_sdma_pkt_open.h` and register-field macros; subtle off-by-one or endian issues would surface as DMA hangs or illegal-instruction interrupts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.h`
Purpose: declaration header exposing the SDMA v2.4 IP block descriptor.

Important symbols/configuration: `extern const struct amdgpu_ip_block_version sdma_v2_4_ip_block;`.

Dependencies/integration: this is the link point used by IP-discovery/registration code to attach the SDMA backend.

Risks/study notes: no policy here; all behavior is in `sdma_v2_4.c`.
