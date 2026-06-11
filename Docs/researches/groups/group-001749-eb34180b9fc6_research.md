## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv50.c`
- Purpose: NV50-family VRAM discovery, timing derivation, mode-register setup, reclocking script construction, and RAM object creation for the framebuffer subdevice.
- Important symbols: `struct nv50_ramseq` caches all hwsq-accessed registers; `struct nv50_ram` embeds `nvkm_ram`; `nv50_ram_timing_calc()` and `nv50_ram_timing_read()` derive the `0x100220..0x100240` timing block; `nv50_ram_calc()` is the main reclock planner; `nv50_ram_prog()`/`nv50_ram_tidy()` execute or discard the script; `nv50_fb_vram_rblock()` estimates allocator block size from controller geometry; `nv50_ram_ctor()`/`nv50_ram_new()` determine RAM type, size, ranks, and initialize register descriptors.
- Dependencies/integration: pulls BIOS perf/pll/rammap/timing tables, GPIO control, PLL calculation, GDDR3 MR calculation, and hwsq macros from `ramseq.h`; exported through `nv50_ram_func` as the NVKM RAM backend.
- Risks/study notes: heavily reverse-engineered with many magic registers/bitfields and chipset conditionals; only GDDR3 MR calculation is wired despite DDR2 timing support; several `-ENOSYS`/`-EINVAL` exits are data-dependent; comments explicitly flag uncertain behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramseq.h`
- Purpose: thin macro layer mapping RAM-sequencing operations onto generic `hwsq` helpers.
- Important symbols: `ram_init`, `ram_exec`, `ram_rd32`, `ram_wr32`, `ram_mask`, `ram_wait_vblank`, `ram_nsec`; register operands are resolved by token pasting onto `r_<addr>` members inside the sequence struct.
- Dependencies/integration: depends only on `<subdev/bus/hwsq.h>` and is the convenience API used throughout `ramnv50.c`.
- Risks/study notes: macro-heavy API hides types and side effects; field naming must exactly match the macro convention.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/regsnv04.h`
- Purpose: register/bitfield definitions for legacy NV04 framebuffer boot/config registers.
- Important symbols: `NV04_PFB_BOOT_0`, `NV04_PFB_CFG0`, plus RAM amount/type/width/UMA bit encodings.
- Dependencies/integration: header-only constants for older FB codepaths.
- Risks/study notes: no logic here; correctness depends on callers interpreting the legacy encodings consistently.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr2.c`
- Purpose: translate BIOS timing data into DDR2 mode-register encodings.
- Important symbols: local `ramxlat` tables `ramddr2_cl` and `ramddr2_wr`; `nvkm_sddr2_calc()` consumes `ram->next->bios` timing versions `0x10`/`0x20` and updates `ram->mr[0]`/`mr[1]`.
- Dependencies/integration: depends on `struct nvkm_ram`, prior MR values, and BIOS timing fields set by FB/RAM code; likely called during reclock/mode programming.
- Risks/study notes: unsupported timing versions or CL/WR values fail with `-ENOSYS`/`-EINVAL`; ODT may be inferred from existing MR state when BIOS timing is absent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr3.c`
- Purpose: DDR3 equivalent of the DDR2 MR encoder, including CWL handling.
- Important symbols: `ramddr3_cl`, `ramddr3_wr`, `ramddr3_cwl`; `nvkm_sddr3_calc()` updates `mr[0]`, `mr[1]`, and `mr[2]`.
- Dependencies/integration: consumes BIOS timing version `0x10` or `0x20`; relies on existing MR bits for some ODT recovery on v0x20.
- Risks/study notes: returns `-ENOSYS` if old timing headers do not expose CWL; translation tables are incomplete by design and reject unknown encodings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/tu102.c`
- Purpose: TU102 framebuffer subdevice wiring, mainly selecting the FB implementation and VPR scrubber behavior.
- Important symbols: `tu102_fb_vpr_scrub_required()` checks bit `0x10` in `0x1fa80c`; `tu102_fb` function table selects inherited GF100/GP102/GM200/GV100 helpers and `gp102_ram_new`; `tu102_fb_new()` chooses `r535_fb_new()` when GSP RM is active, otherwise `gf100_fb_new_()`.
- Dependencies/integration: depends on the GSP presence check, older FB helpers, and module firmware declarations for nvdec scrubber blobs.
- Risks/study notes: scrub-required logic is a single register-bit heuristic; behavior materially changes when GSP RM is enabled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/Kbuild`
- Purpose: build manifest for the FSP subdevice.
- Important symbols/configuration: compiles `base.o`, `gh100.o`, `gb100.o`, and `gb202.o` into `nvkm-y`.
- Dependencies/integration: determines which FSP backends exist in this tree.
- Risks/study notes: 2025 copyright suggests this is a recent addition relative to older Nouveau code nearby.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/base.c`
- Purpose: generic FSP subdevice wrapper and constructor.
- Important symbols: `nvkm_fsp_boot_gsp_fmc()` and `nvkm_fsp_verify_gsp_fmc()` forward through `fsp->func->cot`; `nvkm_fsp_preinit()` waits for secure boot readiness; `nvkm_fsp_new_()` allocates the subdev and initializes an FSP falcon at `0x8f2000`.
- Dependencies/integration: depends on `nvkm_fsp_func` ops from chipset files and Falcon helpers; forms the common base for GH100/GB100/GB202 FSP variants.
- Risks/study notes: public wrappers assume function pointers are present; validation only checks hash/key/signature lengths, not contents.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/gb100.c`
- Purpose: GB100 FSP specialization.
- Important symbols: `gb100_fsp` reuses `gh100_fsp_wait_secure_boot` and `gh100_fsp_boot_gsp_fmc` but advertises CoT version `2` with sizes `48/97/96`; `gb100_fsp_new()` delegates to `nvkm_fsp_new_()`.
- Dependencies/integration: plugs a Blackwell-specific metadata profile into the shared FSP core.
- Risks/study notes: all behavior is hardcoded data selection; any firmware ABI drift would need code changes here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/gb202.c`
- Purpose: GB202 FSP specialization with its own secure-boot wait helper.
- Important symbols: `gb202_fsp_wait_secure_boot()` polls a THERM scratch register for up to 4000 iterations; `gb202_fsp` uses CoT version `2` and reuses `gh100_fsp_boot_gsp_fmc`.
- Dependencies/integration: same base constructor as other FSP variants.
- Risks/study notes: timeout and success criteria are fixed; no richer error decoding is visible.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/gh100.c`
- Purpose: Hopper FSP transport for booting GSP FMC using PFSP message queues and vendor-defined MCTP/NVDM packets.
- Important symbols: packed payload structs `NVDM_PAYLOAD_COT` and `NVDM_PAYLOAD_COMMAND_RESPONSE`; queue helpers `gh100_fsp_poll/send/recv/wait/send_sync`; `gh100_fsp_boot_gsp_fmc()` builds the CoT message; `gh100_fsp_wait_secure_boot()` polls secure-boot completion; `gh100_fsp` publishes CoT version `1` with large `384`-byte key/signature sizes.
- Dependencies/integration: depends on Falcon PIO EMEM access, PFSP queue/head/tail registers, NVHW DRF helpers, and is reused by GB100/GB202 for some operations.
- Risks/study notes: strict packet-layout assumptions, packed structs, and fixed timeouts make this ABI-sensitive; reply validation is good but still narrow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/priv.h`
- Purpose: private FSP ABI between chipset files and the shared constructor.
- Important symbols: `struct nvkm_fsp_func` with `wait_secure_boot` and nested `cot` metadata including `version`, size fields, and `boot_gsp_fmc`; declarations for `nvkm_fsp_new_()` and GH100 helpers.
- Dependencies/integration: included by all FSP implementation files.
- Risks/study notes: firmware compatibility is encoded here as raw lengths and callback presence.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/Kbuild`
- Purpose: build manifest for fuse subdevice implementations.
- Important symbols/configuration: builds `base.o`, `nv50.o`, `gf100.o`, and `gm107.o`.
- Dependencies/integration: controls which chipset fuse readers are available.
- Risks/study notes: no policy logic here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/base.c`
- Purpose: generic fuse subdevice wrapper.
- Important symbols: `nvkm_fuse_read()` dispatches to `fuse->func->read`; `nvkm_fuse_new_()` allocates the object, stores ops, and initializes the spinlock used by some backends.
- Dependencies/integration: common base for NV50/GF100/GM107 readers.
- Risks/study notes: no validation beyond op presence.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/gf100.c`
- Purpose: GF100 fuse register reader with enable/disable sequencing.
- Important symbols: `gf100_fuse_read()` temporarily sets bits in `0x022400` and `0x021000`, reads `0x021100 + addr`, then restores prior state under `fuse->lock`; `gf100_fuse_new()` installs the backend.
- Dependencies/integration: uses low-level MMIO helpers and the generic fuse constructor.
- Risks/study notes: file comment explicitly notes race potential if other code touches the same registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/gm107.c`
- Purpose: simpler GM107 fuse reader.
- Important symbols: `gm107_fuse_read()` directly reads `0x021100 + addr`; `gm107_fuse_new()` refuses creation when `nvkm_gsp_rm()` is active.
- Dependencies/integration: GSP RM presence gates whether native fuse access is allowed.
- Risks/study notes: direct-read path assumes no enable sequencing is required on this generation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/nv50.c`
- Purpose: NV50 fuse reader with a different enable register.
- Important symbols: `nv50_fuse_read()` temporarily sets bit `0x800` in `0x001084`, reads `0x021000 + addr`, then restores state; backend exported via `nv50_fuse_new()`.
- Dependencies/integration: same generic fuse framework as GF100.
- Risks/study notes: comment again acknowledges register-access races.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/priv.h`
- Purpose: private fuse ABI.
- Important symbols: `struct nvkm_fuse_func { u32 (*read)(...) }`, `nvkm_fuse_new_()` declaration, and `nvkm_fuse()` container helper.
- Dependencies/integration: shared by all fuse implementations.
- Risks/study notes: very small interface; all policy is backend-specific.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/Kbuild`
- Purpose: build manifest for GPIO implementations.
- Important symbols/configuration: builds `base.o` plus `nv10.o`, `nv50.o`, `g94.o`, `gf119.o`, `gk104.o`, and `ga102.o`.
- Dependencies/integration: declares the supported GPIO generations in this subset.
- Risks/study notes: none beyond build selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/base.c`
- Purpose: generic GPIO API, DCB lookup, event delivery, init-time reset, and optional power-cable checks.
- Important symbols: `nvkm_gpio_find/set/get/reset`; interrupt event glue `nvkm_gpio_intr_*`; `nvkm_gpio_init()` optionally checks `NvPowerChecks` against DCB tags like `DCB_GPIO_POWER_ALERT`; DMI quirk table resets Apple systems specially.
- Dependencies/integration: depends on BIOS DCB GPIO tables, `nvkm_event`, `nvkm_boolopt`, and per-chip `nvkm_gpio_func` implementations; used by RAM code and likely display/power flows.
- Risks/study notes: behavior is firmware-table-driven and board-specific; power-check failures abort init; Apple quirk is hardcoded.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/g94.c`
- Purpose: G94-class GPIO backend with split interrupt banks.
- Important symbols: `g94_gpio_intr_stat()`/`g94_gpio_intr_mask()` map two MMIO blocks into unified hi/lo bitmasks; the function table reuses `nv50_gpio_drive/sense/reset`.
- Dependencies/integration: plugs into the generic GPIO core with `32` lines.
- Risks/study notes: interrupt packing/unpacking is bit-order sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/ga102.c`
- Purpose: GA102-class GPIO backend.
- Important symbols: `ga102_gpio_reset()` walks BIOS GPIO entries and programs line config at `0x021200 + line*4` and mux-like state at `0x00d740`; `ga102_gpio_drive()`/`sense()` use the same per-line block; interrupt helpers use `0x021640..0x021654`; constructor is disabled when GSP RM is active.
- Dependencies/integration: depends on DCB GPIO BIOS data and the generic GPIO core.
- Risks/study notes: `unk0`/`unk1` fields are still unnamed; native GPIO is intentionally unavailable under GSP RM.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/gf119.c`
- Purpose: GF119-class GPIO backend.
- Important symbols: `gf119_gpio_reset()`, `gf119_gpio_drive()`, and `gf119_gpio_sense()` use `0x00d610`-based per-line registers; interrupt handling is inherited from G94.
- Dependencies/integration: 32-line backend registered through `nvkm_gpio_new_()`.
- Risks/study notes: same unnamed BIOS fields and update-register write as later chips.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/gk104.c`
- Purpose: GK104-class GPIO backend with its own interrupt registers.
- Important symbols: `gk104_gpio_intr_stat()`/`mask()` operate on `0x00dc00/08/80/88`; drive/sense/reset reuse GF119 helpers; constructor is blocked under GSP RM.
- Dependencies/integration: generic GPIO core plus GSP gating.
- Risks/study notes: functionality is mostly mix-and-match reuse, so register mapping correctness is the main concern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/nv10.c`
- Purpose: legacy NV10 GPIO backend with hand-coded line-to-register mapping.
- Important symbols: `nv10_gpio_sense()` and `nv10_gpio_drive()` map lines `0..13` across `0x600818`, `0x60081c`, and `0x600850`; interrupt handling uses `0x001104`/`0x001144`; backend exposes `16` lines.
- Dependencies/integration: oldest GPIO implementation in this subset.
- Risks/study notes: line ranges are irregular; invalid lines return `-EINVAL`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/nv50.c`
- Purpose: NV50 GPIO backend.
- Important symbols: `nv50_gpio_reset()` programs BIOS-default state via `0xe100`/`0xe28c`; `nv50_gpio_location()` maps line numbers to `0xe104/108/280/284`; `drive`, `sense`, and interrupt helpers work from that mapping; backend advertises `16` lines.
- Dependencies/integration: shared helpers for G94-era backends.
- Risks/study notes: register packing is compact and easy to misuse; BIOS fields `unk0`/`unk1` remain unexplained.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/priv.h`
- Purpose: private GPIO ABI.
- Important symbols: `struct nvkm_gpio_func` defines interrupt, drive, sense, and optional reset hooks; exports shared helper declarations for NV50/G94/GF119 implementations.
- Dependencies/integration: central contract used by `base.c` and all backend files.
- Risks/study notes: hook semantics are low-level and lightly documented.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/Kbuild`
- Purpose: build manifest for GSP support.
- Important symbols/configuration: builds generic core (`base.o`, `fwsec.o`), chipset backends (`gv100`, `tu102`, `tu116`, `ga100`, `ga102`, `gh100`, `ad102`, `gb100`, `gb202`), and includes the RM subtree.
- Dependencies/integration: this is the top-level composition point for firmware-managed GPU support.
- Risks/study notes: presence of both pre-RM and RM-heavy paths suggests broad generation coverage with divergent behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/ad102.c`
- Purpose: Ada GSP backend descriptor and firmware version selection.
- Important symbols: `ad102_gsp` reuses GA102 falcon/fwsec/booter machinery and TU102-style lifecycle with RM GPU mapping `ad10x_gpu`; `ad102_gsps[]` prefers RM version `570.144`, then `535.113.01`; firmware macros declare booter/load/unload blobs for AD102-AD107.
- Dependencies/integration: consumed by `nvkm_gsp_new_()` for Ada devices.
- Risks/study notes: supported firmware matrix is explicit and static; no non-firmware fallback is listed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/base.c`
- Purpose: generic GSP subdevice lifecycle, firmware selection, and RM object setup.
- Important symbols: `nvkm_gsp_intr_nonstall()`/`stall()` search `gsp->intr[]`; init/fini/oneinit forward to backend hooks; `nvkm_gsp_dtor_fws()` releases loaded firmware pieces; `nvkm_gsp_load_fw()` loads `gsp/<name>-<ver>` blobs; `nvkm_gsp_new_()` allocates the subdev, selects a firmware interface, optionally allocates an RM descriptor, and constructs the GSP falcon at `0x110000`.
- Dependencies/integration: depends on firmware loader helpers, Falcon helpers, and backend `nvkm_gsp_fwif` tables.
- Risks/study notes: backend hook presence is optional, so unsupported operations often fail at runtime; constructor has several partial-allocation stages.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/fwsec.c`
- Purpose: parse, patch, sign, and boot secure helper firmware (`fwsec-sb`, `fwsec-frts`) used by GSP bring-up and suspend flows.
- Important symbols: app-interface unions, `nvkm_gsp_fwsec_patch()`, `nvkm_gsp_fwsec_v2()`/`v3()` for two firmware descriptor formats, `nvkm_gsp_fwsec_init()`, `nvkm_gsp_fwsec_boot()`, `nvkm_gsp_fwsec_sb[_init]()` and `nvkm_gsp_fwsec_frts()`.
- Dependencies/integration: depends on VBIOS PMU tables, `nvfw` metadata, Falcon firmware/signing helpers, and GSP-managed WPR2/FRTS memory fields.
- Risks/study notes: pointer arithmetic into firmware and BIOS blobs is brittle; structure version handling is strict; register-based post-boot verification is generation-specific and sparse.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/ga100.c`
- Purpose: GA100 GSP backend descriptor.
- Important symbols: `ga100_gsp_flcn` defines Falcon operations including RISC-V IRQ mask and mem-scrub wait; `ga100_gsp` wires TU102-style fwsec/booter/RM lifecycle with GPU map `ga100_gpu`; `ga100_gsps[]` supports RM `570.144`, `535.113.01`, then a `gv100_gsp_nofw` fallback.
- Dependencies/integration: uses `nvkm_gsp_new_()` selection logic and GSP firmware macros.
- Risks/study notes: fallback means the subdev can exist without firmware, but feature coverage will differ sharply.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/ga102.c`
- Purpose: GA10x secure-firmware and booter handling plus backend selection for Ampere/Ada-style GSP.
- Important symbols: `ga102_gsp_reset()`, `ga102_gsp_booter_ctor()` for signed HS bootloader parsing, `ga102_gsp_fwsec_signature()` selecting a compatible signature by fuse version, `ga102_gsp_fwsec`, `ga102_gsp_flcn`, and `ga102_gsps[]` with RM versions `570.144` and `535.113.01`.
- Dependencies/integration: depends on `nvfw` HS/bin metadata, Falcon signing/load helpers, fuse-version registers at `0x8241c0+`, and RM GPU map `ga1xx_gpu`.
- Risks/study notes: signature selection only supports a specific engine-id shape; unexpected firmware/fuse layouts fall back to `WARN_ON` plus `-ENOSYS`/`-EINVAL`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/gb100.c`
- Purpose: GB100/GB102 GSP backend descriptor for FMC-based boot.
- Important symbols: `gb100_gsp` reuses `ga102_gsp_flcn` and `gh100` oneinit/init/fini, sets signature section `.fwsignature_gb10x`, and binds RM GPU map `gb10x_gpu`; firmware macros declare FMC blobs.
- Dependencies/integration: loaded through `gh100_gsp_load()` style infrastructure.
- Risks/study notes: specialization is mostly data selection; assumes Hopper-style FMC flow remains valid.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/gb202.c`
- Purpose: GB20x GSP backend descriptor.
- Important symbols: same pattern as `gb100.c`, but signature section is `.fwsignature_gb20x` and RM GPU map is `gb20x_gpu`; firmware macros cover GB202/203/205/206/207.
- Dependencies/integration: FMC-based GSP boot path.
- Risks/study notes: same minimal specialization and firmware ABI dependency as GB100.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/gh100.c`
- Purpose: Hopper-era FMC-based GSP loader, validator, boot orchestrator, and WPR metadata builder.
- Important symbols: `gh100_gsp_init()` boots GSP-FMC through the FSP and waits for lockdown release; `gh100_gsp_oneinit()` validates the FMC ELF container, extracts `hash`/`signature`/`publickey`/`image` sections, allocates boot memory, and then runs `r535_gsp_oneinit()` plus `gh100_gsp_wpr_meta_init()`; helper routines validate ELF headers/sections and compute CRC32s; `gh100_gsp_fini()` waits for RISC-V halt; `gh100_gsp_load()` loads RM plus `fmc-<ver>` firmware.
- Dependencies/integration: depends on FSP subdev services, Falcon MMIO, RM `r570` GSP/WPR metadata structs, FB size queries, and common r535 GSP lifecycle helpers.
- Risks/study notes: strict custom ELF format validation and fixed section names make firmware compatibility narrow; timeout/error reporting is mailbox-based and not deeply decoded.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/gv100.c`
- Purpose: minimal GSP stub for pre-RM generations or no-firmware operation.
- Important symbols: `gv100_gsp_flcn` contains basic Falcon ops; `gv100_gsp_nofw()` simply returns success; `gv100_gsps[]` contains only the no-firmware path.
- Dependencies/integration: acts as the base fallback backend in several newer fwif tables.
- Risks/study notes: this provides almost no management functionality beyond satisfying object construction.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/priv.h`
- Purpose: private GSP ABI and helper declarations.
- Important symbols: `struct nvkm_gsp_fwif`, firmware declaration macros, `struct nvkm_gsp_func`, externs for chipset-specific falcon/fwsec helpers, and inline wrappers for optional `fwsec_sb` hooks.
- Dependencies/integration: central contract for all GSP backend files and the RM subtree.
- Risks/study notes: large optional surface area means capability mismatches are easy unless each backend fills the right hooks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/Kbuild`
- Purpose: build manifest for generic and versioned GSP RM glue.
- Important symbols/configuration: builds common RM files plus GPU-family descriptors and includes `r535` and `r570` subtrees.
- Dependencies/integration: establishes that RM support is split into cross-generation helpers and version-specific implementations.
- Risks/study notes: version layering matters for understanding call paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ad10x.c`
- Purpose: Ada RM GPU-class descriptor.
- Important symbols: `ad10x_gpu` publishes display classes, usermode class, GPFIFO class and doorbell hook, CE/GR/NVDEC/NVENC/OFA class IDs.
- Dependencies/integration: consumed by `ad102_gsp` RM binding and downstream engine/display constructors.
- Risks/study notes: data-only; incorrect class IDs would surface as allocation/control failures elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/client.c`
- Purpose: generic client-side lifecycle for RM-backed users of GSP.
- Important symbols: `nvkm_gsp_client_ctor()` allocates an IDR slot, initializes the object/event list, and calls `gsp->rm->api->client->ctor`; `nvkm_gsp_client_dtor()` frees the RM client object and removes the IDR entry.
- Dependencies/integration: depends on RM API presence and handle macros like `NVKM_RM_CLIENT(id)`.
- Risks/study notes: cleanup correctness relies on `client->object.client` state; IDR allocation range is tied to the handle encoding scheme.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.c`
- Purpose: generic NVKM engine/object wrappers for GSP RM-managed engines.
- Important symbols: `nvkm_rm_engine_obj_new()` allocates engine-class objects via per-engine RM APIs; `nvkm_rm_engine_ctor()` builds dynamic `nvkm_engine_func` class lists; `nvkm_rm_engine_new()` instantiates CE/GR/NVDEC/NVENC/NVJPG/OFA engines on the device.
- Dependencies/integration: depends on `struct nvkm_rm_gpu` class tables and RM API function groups.
- Risks/study notes: unsupported engine types silently return `-ENODEV`; GR uses a special path while others use per-engine alloc hooks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.h`
- Purpose: declarations for generic RM engine helpers.
- Important symbols: constructors for engines/engine objects plus GR/NVDEC/NVENC-specific new functions.
- Dependencies/integration: shared across generic RM engine sources.
- Risks/study notes: header-only plumbing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ga100.c`
- Purpose: RM GPU-class descriptor for GA100.
- Important symbols: `ga100_gpu` defines usermode, FIFO channel class, CE class, GR classes, and NVDEC class.
- Dependencies/integration: used by the GA100 GSP backend to instantiate RM-managed engines.
- Risks/study notes: no display classes here, which matches data-center orientation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ga1xx.c`
- Purpose: RM GPU-class descriptor for GA10x family.
- Important symbols: `ga1xx_gpu` adds display classes plus usermode, FIFO, CE/GR, NVDEC, NVENC, and OFA class IDs.
- Dependencies/integration: referenced by `ga102_gsp_r535`.
- Risks/study notes: data-only mapping file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb10x.c`
- Purpose: RM GPU-class descriptor for GB10x.
- Important symbols: `gb10x_gpu` uses Blackwell/Hopper usermode and engine classes, including NVJPG and OFA.
- Dependencies/integration: used by `gb100_gsp`.
- Risks/study notes: no display class table is visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb20x.c`
- Purpose: RM GPU-class descriptor for GB20x.
- Important symbols: `gb20x_gpu` includes display classes, Blackwell usermode/fifo, CE with `grce_mask` hook, GR classes, NVDEC/NVENC/NVJPG/OFA classes.
- Dependencies/integration: used by `gb202_gsp`; `grce_mask` influences FIFO runlist decisions later.
- Risks/study notes: only this descriptor in the subset carries CE/GRCE topology policy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gh100.c`
- Purpose: RM GPU-class descriptor for GH100.
- Important symbols: `gh100_gpu` defines Hopper usermode/fifo, CE, GR, NVDEC, NVJPG, and OFA classes.
- Dependencies/integration: bound by the Hopper GSP backend.
- Risks/study notes: no display classes are present here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gpu.h`
- Purpose: schema for per-GPU RM class metadata.
- Important symbols: `struct nvkm_rm_gpu` organizes display/usermode/fifo/CE/GR/NVDEC/NVENC/NVJPG/OFA class IDs and hooks; extern declarations cover all GPU-family descriptors in this subset.
- Dependencies/integration: central ABI consumed by GSP backends, engine creation, display creation, and FIFO setup.
- Risks/study notes: structural coupling is high; missing class fields break distant code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.c`
- Purpose: generic RM-backed GR engine wrapper around version-specific `r535_gr` logic.
- Important symbols: `nvkm_rm_gr_obj_ctor()` turns GR object creation into RM engine-object allocation tied to a channel; `nvkm_rm_gr_init()`/`fini()` invoke optional scrubber hooks from `rm->api->gr`; `nvkm_rm_gr_new()` builds the GR engine and class list from `gpu->gr`.
- Dependencies/integration: depends on `r535_gr_*` helpers and the RM API layout.
- Risks/study notes: scrubber hooks are optional; error recovery after partial construction is minimal.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.h`
- Purpose: private structures for R535 GR context management.
- Important symbols: `struct r535_gr_chan`, `struct r535_gr`, `R515_GR_MAX_CTXBUFS`, and `r535_gr_get_ctxbuf_info()`.
- Dependencies/integration: shared between generic RM GR glue and `r535/gr.c`.
- Risks/study notes: fixed max-context-buffer count is a hard limit in this code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/handles.h`
- Purpose: fixed RM handle namespace used by GSP RM allocations.
- Important symbols: macros such as `NVKM_RM_CLIENT(id)`, `NVKM_RM_DEVICE`, `NVKM_RM_SUBDEVICE`, `NVKM_RM_DISP`, `NVKM_RM_VASPACE`, `NVKM_RM_CHAN(chid)`, and `NVKM_RM_THREED`.
- Dependencies/integration: used across client/device/channel/GR constructors.
- Risks/study notes: collisions or ABI mismatch would be severe because handles are treated as stable protocol constants.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvdec.c`
- Purpose: thin RM-backed NVDEC engine wrapper.
- Important symbols: `nvkm_rm_nvdec_new()` allocates `struct nvkm_nvdec` and delegates class wiring to `nvkm_rm_engine_ctor()`.
- Dependencies/integration: used by generic RM engine construction when NVDEC instances are discovered.
- Risks/study notes: minimal file; failures are almost entirely constructor/path issues.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvenc.c`
- Purpose: thin RM-backed NVENC engine wrapper.
- Important symbols: `nvkm_rm_nvenc_new()` mirrors the NVDEC pattern for `struct nvkm_nvenc`.
- Dependencies/integration: same role as NVDEC wrapper.
- Risks/study notes: same minimal surface and same dependency on class-table correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/Kbuild`
- Purpose: build manifest for the R535 RM implementation layer.
- Important symbols/configuration: compiles RM transport/core (`rm`, `gsp`, `rpc`, `ctrl`, `alloc`, `client`, `device`) plus BAR/FBSR/VMM, display, FIFO, and per-engine modules.
- Dependencies/integration: defines the concrete RM API implementation used by many GSP backends in this subset.
- Risks/study notes: file ordering hints at the layering: transport first, then subsystems.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/alloc.c`
- Purpose: RPC marshalling for RM object allocation and free.
- Important symbols: `r535_gsp_rpc_rm_alloc_get/push/done`, `r535_gsp_rpc_rm_free`, and exported `r535_alloc` API; uses RPC functions `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC` and `FREE`.
- Dependencies/integration: foundational transport used by nearly every higher-level RM object constructor.
- Risks/study notes: RPC status translation is opaque here; `-EAGAIN`/`-EBUSY` are treated specially while other statuses are only logged.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/bar.c`
- Purpose: BAR1/BAR2 management shim for RM-managed GPUs, wrapping `gf100_bar`.
- Important symbols: `r535_bar_flush()`, BAR1/2 init/fini no-wait hooks, `r535_bar_bar2_update_pde()` RPC, and `r535_bar_new_()` which ioremaps BAR2 physical mode and installs custom funcs.
- Dependencies/integration: depends on GF100 BAR/VMM internals, GSP RM BAR metadata, and direct memory mappings to keep CPU/GPU address translation coherent under RM ownership.
- Risks/study notes: several paths only `WARN_ON` on failure; BAR wait hooks are empty; resource lifetime spans ioremap, wrapped VRAM pages, and VMM replacement.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ce.c`
- Purpose: RM-side CE object allocation helper.
- Important symbols: `r535_ce_alloc()` fills `NVC0B5_ALLOCATION_PARAMETERS` with `version = 1` and engine type `COPY0 + inst`; exported as `r535_ce`.
- Dependencies/integration: used by generic RM engine-object allocation when the target engine type is CE.
- Risks/study notes: very small shim; assumes a stable CE allocation ABI.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/client.c`
- Purpose: R535-specific RM root client allocation.
- Important symbols: `r535_gsp_client_ctor()` allocates `NV01_ROOT` using `NV0000_ALLOC_PARAMETERS`, sets `hClient` and `processID = ~0`; exported via `r535_client`.
- Dependencies/integration: plugged into generic `nvkm_gsp_client_ctor()`.
- Risks/study notes: `processID = ~0` is an intentional sentinel but undocumented here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ctrl.c`
- Purpose: RPC marshalling for RM control commands.
- Important symbols: `r535_gsp_rpc_rm_ctrl_get/push/done` and exported `r535_ctrl`; uses `NV_VGPU_MSG_FUNCTION_GSP_RM_CONTROL`.
- Dependencies/integration: this is the generic control-plane transport used heavily by display, FIFO, GR, and device-event code.
- Risks/study notes: reply-buffer ownership is manual; callers must pair `get/push/done` correctly or leak buffers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/device.c`
- Purpose: RM device/subdevice creation plus asynchronous event object management.
- Important symbols: `r535_gsp_device_ctor()`, `r535_gsp_subdevice_ctor()`, `r535_gsp_device_event_ctor()/get()`, `r535_gsp_event_dtor()`, and exported `r535_device`.
- Dependencies/integration: relies on RM alloc/control paths and event-notification control commands; used by display and other RM-managed subsystems that need internal/device-scoped objects.
- Risks/study notes: event lifetime is list-managed under the GSP client mutex; handle values like `0x007e0000` are externally significant.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/disp.c`
- Purpose: large RM-backed display implementation covering channel allocation, output discovery, DP/HDMI/backlight control, hotplug/IRQ events, and NVKM display object creation.
- Important symbols: channel helpers (`r535_chan_user`, `r535_dmac_alloc/init`, `r535_curs_init`), output control (`r535_sor_*`, `r535_dp_*`, `r535_tmds_edid_get`), discovery/acquire logic (`r535_outp_new`, `r535_outp_acquire`, `r535_outp_inherit`), event handlers (`r535_disp_hpd`, `r535_disp_irq`), and lifecycle (`r535_disp_oneinit/init/fini/new`, exported `r535_disp` RM API).
- Dependencies/integration: depends on RM control/alloc transport, ACPI `_DSM` for brightness state, DP AUX and MST controls, direct MMIO for some HDMI/vblank paths, RAMHT, GSP interrupt routing, and GPU-class tables.
- Risks/study notes: this mixes RM RPC with direct register access and many protocol-specific control structs; several hooks are stubbed or TODO-like; resource lifetime across suspend/events/channels is complex and worth tracing carefully.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fbsr.c`
- Purpose: framebuffer suspend/resume save-restore support using RM-managed DMA-backed copies.
- Important symbols: local `struct fbsr`/`fbsr_item`, `r535_fbsr_memlist()`, `fbsr_init()`, `fbsr_send()`, `r535_fbsr_suspend()/resume()`, and `r535_instmem_new()` wrapper.
- Dependencies/integration: depends on instmem object lists, GSP scatter-gather helpers, RM internal FBSR controls, and VRAM/sysmem memory-list RPCs.
- Risks/study notes: bookkeeping is multi-stage and failure-sensitive; runtime-suspend flag is present but unused in visible logic; preserved regions are selected by policy embedded here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fifo.c`
- Purpose: RM-backed FIFO/runlist/channel implementation.
- Important symbols: channel alloc/write/clear path (`r535_chan_alloc`, `r535_chan_ramfc_write`, `r535_chan_ramfc_clear`), runlist and engine construction (`r535_fifo_runl_ctor`, `r535_fifo_xlat_rm_engine_type`, `r535_fifo_ectx_size`), recovery callback `r535_fifo_rc_triggered()`, and exported APIs `r535_fifo`/`r535_fifo_new()`.
- Dependencies/integration: depends on RM control/alloc transport, runlist/chid/vctx frameworks, GR oneinit for context prep, coherent DMA method buffers, and GPU class/engine tables.
- Risks/study notes: several operational hooks are no-ops (`start`, `stop`, runlist block/allow); CHID space is hardcoded to 2048; recovery/error handling spans RPC, DMA, and RM object lifetimes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gr.c`
- Purpose: R535-specific GR context-buffer discovery, golden-context initialization, and per-channel context promotion.
- Important symbols: `r535_gr_promote_ctx()` builds `NV2080_CTRL_GPU_PROMOTE_CTX` requests; `r535_gr_chan_new()` allocates per-channel promoted context state; `r535_gr_get_ctxbuf_info()` translates RM buffer IDs into allocation/mapping policy; `r535_gr_oneinit()` allocates a temporary golden channel/VMM, fetches RM context-buffer requirements, promotes a golden context, and primes RM by allocating a 3D object; `r535_gr_dtor()` frees cached global buffers.
- Dependencies/integration: depends on FIFO channel allocation, VMM/memory mapping, RM internal static GR info controls, and the generic RM GR wrapper in `rm/gr.c`.
- Risks/study notes: context-buffer mapping is heuristic and partially hardcoded; global vs per-channel ownership is subtle; the oneinit unwind path is long and failure-prone.
