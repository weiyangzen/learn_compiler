## `sources/bpf-next/drivers/gpu/drm/tegra/sor.c`
- Purpose: main Tegra SOR (Serial Output Resource) DRM driver for HDMI/DP/eDP transport blocks, including SoC capability tables, mode programming, link training, HDMI 2.0/SCDC, audio handoff, debugfs, runtime PM, and platform probe/remove.
- Important symbols:
  - Data/config: `tegra_sor`, `tegra_sor_soc`, `tegra_sor_regs`, `tegra_sor_state`, `tegra_sor_config`, `tegra_sor_hdmi_settings`.
  - DP path: `tegra_sor_dp_link_apply_training()`, `tegra_sor_dp_link_configure()`, `tegra_sor_compute_config()`, `tegra_sor_apply_config()`.
  - HDMI path: `tegra_sor_hdmi_enable()`, `tegra_sor_hdmi_setup_avi_infoframe()`, SCDC helpers, HDMI audio helpers.
  - Lifecycle: `tegra_sor_probe()`, `tegra_sor_init()/exit()`, runtime suspend/resume, `tegra_sor_attach()/detach()/power_up()/power_down()`.
  - SoC tables: `tegra124_sor`, `tegra132_sor`, `tegra210_sor`, `tegra210_sor1`, `tegra186_sor`, `tegra194_sor`.
- Dependencies: Linux clk/reset/regulator/PM/device-tree APIs; Tegra host1x and display controller helpers (`dc.h`, `dp.h`, `drm.h`, `hda.h`); DRM connector/encoder helpers, DP AUX/link helpers, SCDC, EDID/ELD, debugfs, panel API; register definitions from `sor.h`; tracing from `trace.h`.
- Integration role:
  - Bridges Tegra display heads to external links and panels.
  - Chooses HDMI vs DP ops from DT topology (`nvidia,dpaux`, `nvidia,panel`) and SoC feature flags.
  - Uses DP AUX for link probing/training and HDMI IRQ/audio scratch registers for HDA coordination.
  - Exposes debugfs `crc` and `regs` for live inspection.
- Risks:
  - Hardware sequencing is timing-sensitive and full of polling loops and fixed delays; failures mostly surface as `-ETIMEDOUT`.
  - Many `XXX`/`TODO` comments and undocumented “not in TRM” programming steps indicate incomplete hardware-model certainty.
  - HDMI tuning is table-driven and partly compile-time-selected (`#if 1`); bad tables can silently destabilize signal integrity.
  - `tegra_sor_mode_set()` explicitly notes register/timing programming may not match definitions.
  - DP/HDMI flows clamp or force computed values (`watermark`, TU parameters), so edge modes may work through heuristics rather than strict derivation.
- Study notes:
  - Read in layers: SoC tables first, then probe/init, then HDMI enable/disable path, then DP enable/disable path.
  - `lane_map`, XBAR config, and per-SoC `regs` offsets are the key hardware abstraction points.
  - The local `clk_pad` implementation exists only for Tegra210-and-earlier fallback; later SoCs expect BPMP-provided clocks.

## `sources/bpf-next/drivers/gpu/drm/tegra/sor.h`
- Purpose: register/bitfield header for the SOR block; this is the hardware-facing ABI used by `sor.c`.
- Important symbols:
  - Core state/power: `SOR_SUPER_STATE*`, `SOR_STATE*`, `SOR_PWR`, `SOR_TEST`.
  - PLL/pad/link control: `SOR_PLL*`, `SOR_DP_PADCTL*`, `SOR_DP_LINKCTL*`, `SOR_DP_CONFIG*`, `SOR_DP_TPG`.
  - HDMI/audio/infoframes: `SOR_HDMI_*`, `SOR_AUDIO_*`, `SOR_INT_*`.
  - Timing/XBAR/PWM/debug: `SOR_HEAD_STATE*`, `SOR_XBAR_*`, `SOR_PWM_*`, `SOR_CRC*`.
- Dependencies: pure macro header; consumed primarily by `sor.c`.
- Integration role: centralizes bit encodings so `sor.c` can mix generic register names with SoC-specific base offsets from `struct tegra_sor_regs`.
- Risks:
  - Macro-heavy register programming is easy to misuse; several masks/encodings assume caller clears fields first.
  - Some register semantics are unclear even in comments (`SOR_PLL1_LOADADJ_MASK` marked “read-only bit?”), so the header should not be treated as fully authoritative documentation.
- Study notes:
  - Pair this file with `tegra_sor_regs` in `sor.c`: symbolic register IDs are stable, but actual offsets vary by SoC generation.
  - Audio/infoframe macros are especially useful for following IRQ-driven HDA enable/disable flow.

## `sources/bpf-next/drivers/gpu/drm/tegra/submit.c`
- Purpose: implements Tegra DRM channel job submission UAPI on top of host1x jobs, including user gather copying, relocation patching, syncpoint selection, command validation, pinning, runtime PM, and syncobj fence handling.
- Important symbols:
  - Private gather buffer object: `struct gather_bo` plus `gather_bo_ops`.
  - User copy/validation helpers: `alloc_copy_user_array()`, `submit_copy_gather_data()`, `submit_process_bufs()`, `submit_write_reloc()`.
  - Job construction: `submit_get_syncpt()`, `submit_job_add_gather()`, `submit_create_job()`.
  - Completion/lifetime: `release_job()`, `tegra_drm_ioctl_channel_submit()`.
- Dependencies: host1x BO/job/syncpoint APIs, DMA mapping/scatterlist, DRM syncobj and fence APIs, Tegra mapping/context structures from `uapi.h`/`submit.h`, firewall validator `tegra_drm_fw_validate()`.
- Integration role:
  - Consumes mappings created by `uapi.c`.
  - Produces `host1x_job` objects for engine clients exposed through Tegra DRM contexts.
  - Carries per-submit metadata (`tegra_drm_submit_data`) into firewall validation and job release cleanup.
- Risks:
  - `submit_write_reloc()` has an explicit `TODO` for checking `target_offset` bounds against the mapped BO; relocation patching currently trusts that offset.
  - `tegra_drm_ioctl_channel_submit()` treats any nonzero `dma_fence_wait_timeout()` result as failure, but success is normally positive; visible code suggests successful waits may be misreported as timeout.
  - If `host1x_fence_create()` returns `ERR_PTR`, code still falls through to `drm_syncobj_replace_fence(syncobj, fence)`, which looks unsafe.
  - Gather input is size-capped (`0x4000` bytes, `16383` words per gather), so large jobs must be split before reaching this layer.
- Study notes:
  - The trust boundary is narrow: userspace arrays are copied, relocation indices are bounds-checked into the copied gather buffer, then firewall validation runs before host1x submission.
  - Memory-context support and stream-ID fallback are handled late, after pinning and before powering the engine.

## `sources/bpf-next/drivers/gpu/drm/tegra/submit.h`
- Purpose: small internal header for submit-path metadata and firewall validation prototype.
- Important symbols:
  - `struct tegra_drm_used_mapping`
  - `struct tegra_drm_submit_data`
  - `tegra_drm_fw_validate()`
- Dependencies: relies on `struct tegra_drm_mapping` and `struct tegra_drm_client` declarations from surrounding Tegra DRM code.
- Integration role: links `submit.c` with firewall-aware engines by carrying the set of mapped BOs referenced by a job.
- Risks: thin interface; correctness depends on external validator honoring `used_mappings` semantics.
- Study notes: the header exists to decouple generic submit plumbing from engine-specific command firewall logic.

## `sources/bpf-next/drivers/gpu/drm/tegra/trace.c`
- Purpose: instantiates Tegra DRM tracepoints.
- Important symbols: `#define CREATE_TRACE_POINTS` and inclusion of `trace.h`.
- Dependencies: Linux tracepoint infrastructure and the event definitions in `trace.h`.
- Integration role: single compilation unit that emits tracepoint symbols used by Tegra display/register-access helpers.
- Risks: none in logic; all behavior is in generated tracepoint machinery.
- Study notes: standard kernel tracepoint pattern.

## `sources/bpf-next/drivers/gpu/drm/tegra/trace.h`
- Purpose: declares trace events for register reads/writes across Tegra DRM sub-blocks.
- Important symbols:
  - Event class `register_access`
  - Concrete events: `dc_*`, `hdmi_*`, `dsi_*`, `dpaux_*`, `sor_*`
  - Trace inclusion directives `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE`
- Dependencies: `linux/tracepoint.h`, `struct device`, `dev_name()`.
- Integration role: gives low-level instrumentation hooks used by helpers such as `tegra_sor_readl()` / `tegra_sor_writel()`.
- Risks:
  - High-frequency register tracing can be expensive and noisy when enabled.
  - Relative `TRACE_INCLUDE_PATH` is build-sensitive by design, though this is a normal kernel pattern.
- Study notes: the event payload is minimal: device pointer, register offset, and 32-bit value.

## `sources/bpf-next/drivers/gpu/drm/tegra/uapi.c`
- Purpose: implements Tegra DRM channel/mapping/syncpoint ioctls and per-file lifetime management for the newer host1x-oriented UAPI.
- Important symbols:
  - Mapping lifetime: `tegra_drm_mapping_release()`, `tegra_drm_mapping_put()`
  - Context lifetime: `tegra_drm_channel_context_close()`, `tegra_drm_uapi_close_file()`
  - Ioctls: `tegra_drm_ioctl_channel_open/close/map/unmap/syncpoint_allocate/free/wait()`
  - Client lookup: `tegra_drm_find_client()`
- Dependencies: host1x channel/syncpoint/memory-context APIs, Tegra GEM lookup, xarray/kref, DRM timeout helpers, IOMMU capability checks, `uapi.h`.
- Integration role:
  - Creates `tegra_drm_context` objects keyed in `fpriv->contexts`.
  - Pins GEM BOs into engine-visible IOVA mappings consumed later by `submit.c`.
  - Allocates client-managed syncpoints that jobs can signal or wait on.
- Risks:
  - Context isolation is opportunistic: only enabled when IOMMU mapping exists and the client advertises `can_use_memory_ctx`.
  - `legacy_contexts` exists in `tegra_drm_file` but is unused here, so readers need to distinguish legacy and new UAPI state carefully.
- Study notes:
  - Locking is coarse at file level (`fpriv->lock`) while mapping/context object lifetime uses `kref`.
  - `channel_map` chooses DMA direction from user flags; that direction affects cache and ownership semantics of the pinned BO.

## `sources/bpf-next/drivers/gpu/drm/tegra/uapi.h`
- Purpose: shared internal declarations for Tegra DRM UAPI state and ioctl entry points.
- Important symbols:
  - `struct tegra_drm_file` with `legacy_contexts`, `lock`, `contexts`, `syncpoints`
  - `struct tegra_drm_mapping` with refcount, pinned `host1x_bo_mapping`, BO handle, and IOVA range
  - Prototypes for all channel/syncpoint ioctls and cleanup helpers
- Dependencies: DMA types, `idr`, `kref`, `xarray`, DRM core types.
- Integration role: the common contract between Tegra DRM file-private state, `uapi.c`, and `submit.c`.
- Risks: mixing legacy/new state in one struct means future changes must preserve both lifetime domains.
- Study notes: `iova_end` is stored explicitly, which is useful for later relocation or firewall bounds checks even though this subset does not fully enforce it.

## `sources/bpf-next/drivers/gpu/drm/tegra/vic.c`
- Purpose: Tegra VIC DRM client driver, handling firmware loading/boot, runtime PM, host1x client registration, stream-ID setup, and submission hooks for the video image compositor engine.
- Important symbols:
  - Data/config: `struct vic`, `struct vic_config`, per-SoC `vic_t*_*config`.
  - Firmware/boot: `vic_load_firmware()`, `vic_boot()`.
  - Host1x lifecycle: `vic_init()`, `vic_exit()`, `vic_probe()`, `vic_remove()`.
  - PM: `vic_runtime_resume()`, `vic_runtime_suspend()`.
  - Client ops: `vic_open_channel()`, `vic_can_use_memory_ctx()`, `vic_ops`.
- Dependencies: host1x channel/syncpoint/IOMMU APIs, Tegra DRM client registration, Falcon firmware helpers, DMA APIs, reset/clk/runtime PM, register constants from `vic.h`.
- Integration role:
  - Registers VIC as a Tegra DRM submit-capable engine (`submit = tegra_drm_submit`).
  - Decides whether per-context memory isolation is usable based on firmware generation and SID support.
  - Programs stream IDs so firmware and job buffers address the correct IOMMU context.
- Risks:
  - Context isolation is firmware-sensitive; old firmware using FCE via `STREAMID0` disables isolation.
  - `vic_load_firmware()` sets `vic->falcon.firmware.virt/iova` before `falcon_load_firmware()` succeeds, but on cleanup frees memory without visibly clearing those fields; later calls could falsely think firmware is loaded.
  - Runtime resume depends on firmware availability and boot sequencing; failures fall back to reset+clock teardown.
- Study notes:
  - `supports_sid` is the key per-SoC capability bit.
  - There are two firmware allocation paths: coherent DMA if no IOMMU group, shared-domain allocation otherwise.

## `sources/bpf-next/drivers/gpu/drm/tegra/vic.h`
- Purpose: VIC register/method/firmware-layout definitions consumed by `vic.c`.
- Important symbols:
  - Methods: `VIC_SET_FCE_UCODE_SIZE`, `VIC_SET_FCE_UCODE_OFFSET`
  - Registers: `VIC_THI_STREAMID0/1`, `VIC_TFBIF_TRANSCFG`, `NV_PVIC_MISC_PRI_VIC_CG`
  - Bit helpers: `TRANSCFG_ATT()`, clockgating macros
  - Firmware offsets: `VIC_UCODE_FCE_HEADER_OFFSET`, `VIC_UCODE_FCE_DATA_OFFSET`, `FCE_UCODE_SIZE_OFFSET`
- Dependencies: internal-only macro header.
- Integration role: exposes the hardware programming constants needed for firmware boot and SID routing.
- Risks: firmware header offsets are hard-coded ABI assumptions; any firmware format drift would break `vic_boot()`/`vic_load_firmware()`.
- Study notes: this file is small but essential for understanding why `vic.c` parses firmware memory directly.

## `sources/bpf-next/drivers/gpu/drm/tests/Makefile`
- Purpose: build list for DRM KUnit tests in this directory.
- Important configuration:
  - `CONFIG_DRM_KUNIT_TEST_HELPERS` builds `drm_kunit_helpers.o`.
  - `CONFIG_DRM_KUNIT_TEST` builds a broad suite of helper/core tests.
  - `CFLAGS_drm_mm_test.o := $(DISABLE_STRUCTLEAK_PLUGIN)` applies a per-object compiler override.
- Dependencies: Kconfig symbols and the individual test source files.
- Integration role: wires DRM unit tests into the kernel build; this subset includes generic DRM tests, not Tegra-specific ones.
- Risks: no visible Tegra-targeted tests in this manifest, so Tegra code here depends on generic DRM/host1x coverage elsewhere.
- Study notes: useful as an inventory of currently enabled DRM KUnit coverage.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_atomic_state_test.c`
- Purpose: KUnit coverage for DRM atomic-state helpers, especially connector-change-triggered modesets and clone-mode validation.
- Important symbols:
  - Test harness: `drm_atomic_test_priv`, `drm_atomic_test_init_drm_components()`, `set_up_atomic_state()`
  - Encoder callback counter: `modeset_counter`, `drm_test_encoder_mode_set()`
  - Tests: `drm_test_check_connector_changed_modeset()`, `drm_test_check_in_clone_mode()`, `drm_test_check_valid_clones()`
  - Parameter data: `drm_clone_mode_test`, `drm_clone_mode_tests`, `drm_valid_clone_mode_tests`
- Dependencies: DRM atomic helpers/UAPI, KUnit DRM helpers, probe helper, modeset acquire/backoff flow.
- Integration role: verifies generic DRM helper behavior that downstream drivers rely on when connectors or encoder masks change.
- Risks:
  - Uses a file-global `modeset_counter`; current tests compare deltas, but global state could complicate future parallelization or additional cases.
  - Test topology is intentionally synthetic: one CRTC, three encoders, two connectors.
- Study notes:
  - Good reference for minimal atomic test setup.
  - Clone-mode validity is modeled entirely through `possible_clones` and `encoder_mask`.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_atomic_test.c`
- Purpose: focused KUnit test for `drm_atomic_get_connector_for_encoder()`.
- Important symbols:
  - Harness: `drm_atomic_test_priv`, `create_device()`
  - Test: `drm_test_drm_atomic_get_connector_for_encoder()`
- Dependencies: DRM atomic helpers/state helpers, encoder and modeset helper vtables, KUnit DRM helpers.
- Integration role: checks a small but common helper used by drivers manipulating encoder/connector ownership.
- Risks: narrow scope; only covers a single enabled connector/encoder path.
- Study notes: clean example of creating the smallest usable atomic DRM topology.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_bridge_test.c`
- Purpose: KUnit tests for DRM bridge helper behavior, including current-state lookup, reset/power-cycle behavior, and `devm_drm_bridge_alloc()` lifetime.
- Important symbols:
  - Synthetic bridge wrapper: `drm_bridge_priv`, `bridge_to_priv()`
  - Atomic vs legacy bridge funcs: `drm_test_bridge_atomic_funcs`, `drm_test_bridge_legacy_funcs`
  - Harness: `drm_bridge_init_priv`, `drm_test_bridge_init()`
  - Test groups: `drm_test_drm_bridge_get_current_state_*`, `drm_test_drm_bridge_helper_reset_crtc_*`, `drm_test_drm_bridge_alloc_*`
- Dependencies: bridge core/helper APIs, bridge connector API, atomic state helpers, KUnit DRM helpers.
- Integration role: exercises generic bridge semantics relied on by bridge and encoder drivers without requiring hardware.
- Risks:
  - Tests are behaviorally rich but topology-simple; multi-bridge chains and real hardware timing are outside scope.
  - Legacy bridge current-state test intentionally skips locking because non-atomic bridges lack initialized `base.lock`.
- Study notes:
  - Useful contrast between legacy `.enable/.disable` and atomic `.atomic_enable/.atomic_disable`.
  - Demonstrates KUnit action wrappers for automatic bridge removal.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_client_modeset_test.c`
- Purpose: KUnit tests for client modeset command-line mode selection.
- Important symbols:
  - Harness: `drm_client_modeset_test_priv`, `drm_client_modeset_test_init()`
  - Mode provider: `drm_client_modeset_connector_get_modes()`
  - Tests: `drm_test_pick_cmdline_res_1920_1080_60()`, `drm_test_pick_cmdline_named()`
  - Parameter data: `drm_connector_pick_cmdline_mode_tests`
- Dependencies: DRM connector/mode/probe helpers, EDID/mode generation helpers, KUnit.
- Integration role: validates `drm_connector_pick_cmdline_mode()` against both numeric command lines and named analog TV modes.
- Risks:
  - Coverage is selection-focused, not parser-focused; it assumes parser correctness provided elsewhere.
  - File notes it is directly included by `drm_client_modeset.c`, so it intentionally avoids `MODULE_*` macros.
- Study notes: shows how to synthesize mode lists through `.get_modes` and then test pick logic after a normal probe pass.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_cmdline_parser_test.c`
- Purpose: broad KUnit coverage for `drm_mode_parse_command_line_for_connector()`.
- Important symbols:
  - Large family of parser tests covering force flags, resolutions, refresh, bpp, CVT/reduced blanking, interlace, margins, digital-vs-analog force semantics, rotation/reflection, TV mode options, and invalid inputs.
  - Parameter sets: `drm_cmdline_invalid_tests`, `drm_cmdline_tv_option_tests`
  - Synthetic connectors: `no_connector`, `connector_hdmi`, `connector_dvi`
- Dependencies: DRM connector and mode helpers plus KUnit.
- Integration role: regression net for kernel command-line display-mode parsing, which many DRM drivers consume indirectly.
- Risks:
  - This is parser-only coverage; it does not validate that every accepted mode string maps to a real probed mode later.
  - The file is long and table-driven, so extending it carelessly can make failures harder to localize.
- Study notes:
  - Good catalog of accepted and rejected cmdline grammar.
  - Pay attention to cases where connector type changes semantics, especially `D`/digital-force behavior and TV mode parsing.
