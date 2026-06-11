## `sources/bpf-next/drivers/dpll/dpll_netlink.c`
Purpose: generic-netlink control plane for the kernel DPLL framework, covering device/pin lookup, GET/SET paths, dump iteration, and multicast notifications. Important symbols: `dpll_device_get_one()`, `dpll_cmd_pin_get_one()`, `dpll_*_event_send()`, `dpll_*_set()` helpers, `dpll_pre_doit()/post_doit()`, `dpll_pin_pre_doit()/post_doit()`, and availability gating via `dpll_pin_available()` plus global xarrays and `dpll_lock`. Integration: depends on driver-provided `dpll_device_ops`/`dpll_pin_ops`, generated family/policies from `dpll_nl.*`, and UAPI attrs in `<uapi/linux/dpll.h>`; risks are many multi-object update paths with manual rollback, feature behavior that silently depends on optional ops, and dump/event correctness hinging on lock discipline and xarray registration marks. Study notes: track one full attribute lifecycle from policy to `*_set()` callback to notification, and note compatibility handling such as legacy PPM vs PPT FFO export.

## `sources/bpf-next/drivers/dpll/dpll_netlink.h`
Purpose: tiny internal header exposing notification entry points used by DPLL core/driver code. Important symbols: `dpll_device_create_ntf()`, `dpll_device_delete_ntf()`, `dpll_pin_create_ntf()`, `dpll_pin_delete_ntf()`. Integration/risk: this is a narrow ABI between core pieces; omission of change-notification declarations here suggests change paths are exported elsewhere, so callers must include the right headers and follow locking contracts from the implementation.

## `sources/bpf-next/drivers/dpll/dpll_nl.c`
Purpose: auto-generated generic-netlink family description and attribute validation tables derived from `Documentation/netlink/specs/dpll.yaml`. Important symbols/config: nested `nla_policy` tables, `dpll_nl_ops[]`, multicast group `"monitor"`, and `struct genl_family dpll_nl_family` with `parallel_ops = true`. Integration/risk: binds netlink command numbers to the handwritten handlers in `dpll_netlink.c`; any spec drift between generated policies/UAPI and handwritten attribute handling will become a runtime contract bug.

## `sources/bpf-next/drivers/dpll/dpll_nl.h`
Purpose: generated declarations for the DPLL generic-netlink family, policies, operation hooks, and multicast group enum. Important symbols: extern policy arrays, pre/post-doit prototypes, `dpll_nl_family`, and `DPLL_NLGRP_MONITOR`. Integration/risk: this is the compile-time contract between generated netlink description and manual implementation; stale regeneration would break build or semantic compatibility.

## `sources/bpf-next/drivers/dpll/zl3073x/Kconfig`
Purpose: build-time feature selection for the Microchip ZL3073x family core plus I2C/SPI transports. Important config: `CONFIG_ZL3073X` depends on `NET`, selects `DPLL`, `NET_DEVLINK`, `REGMAP`; transport variants select `REGMAP_I2C` or `REGMAP_SPI` and the core symbol. Integration/risk: transport modules are thin wrappers over the shared core, so wrong config combinations mostly affect build coverage and module packaging rather than runtime logic.

## `sources/bpf-next/drivers/dpll/zl3073x/Makefile`
Purpose: object composition for the core and bus-specific modules. Important config: `zl3073x-objs := chan.o core.o devlink.o dpll.o flash.o fw.o out.o prop.o ref.o synth.o`, with separate `zl3073x_i2c.o` and `zl3073x_spi.o`. Integration/risk: file list shows the driver architecture clearly; missing objects here would silently drop subsystem functionality even if code exists.

## `sources/bpf-next/drivers/dpll/zl3073x/chan.c`
Purpose: cached state management for each hardware DPLL channel, including fetch/update from registers and commit back through the DPLL mailbox. Important symbols: `zl3073x_chan_state_fetch()`, `zl3073x_chan_state_update()`, `zl3073x_chan_state_set()`, mailbox operations via `zl3073x_mb_op()`, and config-change detection with `memcmp` on grouped fields. Integration/risk: depends on `core` register helpers and `regs.h`; partial state caching makes mailbox writes efficient, but stale cache or failed mid-sequence writes can desynchronize software and hardware expectations.

## `sources/bpf-next/drivers/dpll/zl3073x/chan.h`
Purpose: channel-state data model plus bitfield accessors for mode, selected reference, priorities, lock state, and refsel status. Important symbols: `struct zl3073x_chan` with `cfg` and `stat` groups, and helpers like `zl3073x_chan_mode_get/set()`, `zl3073x_chan_ref_prio_get/set()`, `zl3073x_chan_lock_state_get()`. Integration/risk: these inline accessors encode hardware register layout from `regs.h`; if register definitions change, every higher-level DPLL mode/priority/state decision changes with them.

## `sources/bpf-next/drivers/dpll/zl3073x/core.c`
Purpose: central device bring-up, regmap-backed register I/O, periodic monitoring, mailbox/HW-register helpers, chip ID detection, and lifecycle start/stop for all child DPLLs. Important symbols/config: `zl3073x_regmap_config`, `zl3073x_read/write_u{8,16,32,48}()`, `zl3073x_mb_op()`, `zl3073x_dev_start()/stop()`, `zl3073x_dev_probe()`, and periodic work updating refs/channels/measurements every 500 ms. Integration: glues regmap, devlink, DPLL registration, flash support, synth/ref/out/channel caches, and workqueue monitoring; risks are lock-sensitive multi-register accesses, endian/width conversion correctness, and the design choice to expose only devlink when firmware readiness bit is unset.

## `sources/bpf-next/drivers/dpll/zl3073x/core.h`
Purpose: shared internal API and the main `struct zl3073x_dev` definition. Important symbols: chip flags/info, device fields for cached state arrays, DPLL list, kthread worker, devlink parameters, helper macros like `HWREG_SEQ_ITEM`, and many inline topology/frequency helpers (`zl3073x_dev_output_pin_freq_get()`, `zl3073x_dev_out_dpll_get()`, etc.). Integration/risk: this is the driver’s backbone header; study it first because most other files manipulate `zl3073x_dev` through these helpers, and the inline computations encode cross-module assumptions about synth/output/reference topology.

## `sources/bpf-next/drivers/dpll/zl3073x/devlink.c`
Purpose: devlink integration for device info reporting, driver reinit reload, flash-update orchestration, and the `clock_id` parameter. Important symbols: `zl3073x_devlink_info_get()`, reload down/up callbacks, `zl3073x_devlink_flash_update()`, `zl3073x_devm_alloc()`, and devlink parameter validation/registration. Integration/risk: tightly coupled to `core`, `flash`, and `fw`; reload and flash paths stop normal DPLL operation and later restart it, so failure handling must preserve recoverability and keep user-visible `clock_id` state coherent.

## `sources/bpf-next/drivers/dpll/zl3073x/devlink.h`
Purpose: internal declarations for devlink-related helpers. Important symbols: allocator, register function, and flash status notifier. Integration/risk: thin contract header; changes here ripple into both probe paths and flash logic.

## `sources/bpf-next/drivers/dpll/zl3073x/dpll.c`
Purpose: DPLL-subsystem adapter for ZL3073x channels and pins, mapping hardware state and controls onto `struct dpll_device_ops` and `struct dpll_pin_ops`. Important symbols: `struct zl3073x_dpll_pin`, input/output pin ops tables, device ops table, registration helpers, change detection in `zl3073x_dpll_changes_check()`, and mode/state/frequency/esync/ref-sync/phase operations. Integration: depends on cached state from `ref/chan/out/synth`, firmware node-derived properties from `prop`, and kernel DPLL core registration APIs; main risks are semantic mismatches between hardware modes and generic DPLL model, cross-pin/output arithmetic edge cases, and periodic notification noise or missed changes due to cached comparison logic.

## `sources/bpf-next/drivers/dpll/zl3073x/dpll.h`
Purpose: type and lifecycle declarations for one ZL3073x channel represented as a DPLL device. Important symbols: `struct zl3073x_dpll` fields for monitoring flags, last lock status, pin list, and deferred change work, plus alloc/register/unregister/check helpers. Integration/risk: callers rely on this object as the per-channel bridge between device-global state and DPLL-core callbacks.

## `sources/bpf-next/drivers/dpll/zl3073x/flash.c`
Purpose: low-level flash-mode control and image programming primitives used by devlink flash update. Important symbols: `zl3073x_flash_mode_enter()/leave()`, `zl3073x_flash_download()`, `zl3073x_flash_cmd_wait()`, `zl3073x_flash_sectors()`, `zl3073x_flash_page()`, `zl3073x_flash_page_copy()`, and hard-coded pre/post/reset HW-register sequences. Integration/risk: depends on raw HW-register access helpers from `core`; this is high-risk code because it changes device execution mode, uses timing/polling and interrupt checks, and encodes opaque magic sequences that are effectively hardware ABI.

## `sources/bpf-next/drivers/dpll/zl3073x/flash.h`
Purpose: public internal interface for flash-mode and flashing operations. Important symbols: mode enter/leave plus sector/page/copy operations. Integration/risk: small but critical API surface used by firmware flashing orchestration.

## `sources/bpf-next/drivers/dpll/zl3073x/fw.c`
Purpose: parse textual firmware bundles into named components and dispatch each component through the correct flash method. Important symbols/config: `enum zl3073x_flash_type`, `component_info[]` with names, max sizes, load addresses, destination pages, and copy-page rules, plus `zl3073x_fw_load()`, `zl3073x_fw_flash()`, and component alloc/free helpers. Integration/risk: coupled to `flash.c` and the exact firmware text format (`"<name> <count>"` followed by hex words); parsing is simple and fragile, so malformed input or wrong component sizing/page metadata directly affects flash safety.

## `sources/bpf-next/drivers/dpll/zl3073x/fw.h`
Purpose: definitions for firmware component IDs, component/container structs, and load/flash/free APIs. Important symbols: `enum zl3073x_fw_component_id`, `struct zl3073x_fw_component`, `struct zl3073x_fw`. Integration/risk: this header defines the in-memory firmware bundle model shared by devlink flashing code.

## `sources/bpf-next/drivers/dpll/zl3073x/i2c.c`
Purpose: I2C transport probe wrapper for the shared core driver. Important symbols/config: `zl3073x_i2c_probe()`, `devm_regmap_init_i2c()`, device-id and OF match tables, `module_i2c_driver()`. Integration/risk: nearly all logic is delegated to `core`; main study point is that transport drivers only provide bus-specific regmap setup and compatible strings.

## `sources/bpf-next/drivers/dpll/zl3073x/out.c`
Purpose: cached state fetch/set for output blocks via the output mailbox. Important symbols: `zl3073x_out_state_fetch()`, `zl3073x_out_state_set()`, invariant-vs-config grouping, and guarded mailbox read/write sequences. Integration/risk: used heavily by DPLL output-pin ops; incorrect divisor/width/esync cache handling would corrupt output timing, and zero-divisor checks show hardware may present invalid state that must be rejected.

## `sources/bpf-next/drivers/dpll/zl3073x/out.h`
Purpose: output-state representation plus inline decoding of output mode/control bits. Important symbols: `struct zl3073x_out`, `zl3073x_out_clock_type_get/set()`, `zl3073x_out_signal_format_get()`, `zl3073x_out_is_diff()`, `zl3073x_out_is_ndiv()`, `zl3073x_out_synth_get()`. Integration/risk: these helpers are used in property generation, DPLL pin registration, and output frequency math, so they encode key ABI assumptions about output signaling modes.

## `sources/bpf-next/drivers/dpll/zl3073x/prop.c`
Purpose: derive DPLL pin properties from live hardware state plus optional firmware-node metadata. Important symbols: `zl3073x_pin_props_get()/put()`, `zl3073x_pin_check_freq()`, firmware node lookup under `"input-pins"`/`"output-pins"`, package-label generation, supported-frequency filtering, and `zl3073x_prop_dpll_type_get()`. Integration/risk: bridges DT/ACPI description into kernel DPLL registration; unsupported firmware metadata is mostly warned-and-ignored, so misdescribed platforms may still probe but expose incomplete or surprising pin capabilities.

## `sources/bpf-next/drivers/dpll/zl3073x/prop.h`
Purpose: declarations for property extraction and the transient `zl3073x_pin_props` container used during pin registration. Important symbols: `struct zl3073x_pin_props`, `zl3073x_prop_dpll_type_get()`, `zl3073x_pin_props_get()/put()`. Integration/risk: memory ownership matters here because DPLL-core property pointers borrow data from this wrapper until registration copies or consumes them.

## `sources/bpf-next/drivers/dpll/zl3073x/ref.c`
Purpose: input-reference cached state management, frequency factorization, and mailbox-based config commit. Important symbols: `zl3073x_ref_freq_factorize()`, `zl3073x_ref_state_fetch()/update()/set()`, special handling for differential N pins sharing P-pin configuration, and dynamic choice between 32-bit and 48-bit phase-comp registers. Integration/risk: referenced by DPLL pin ops and monitoring work; correctness depends on frequency factorization rules and shared differential-pin semantics, which are easy places for hidden hardware-model bugs.

## `sources/bpf-next/drivers/dpll/zl3073x/ref.h`
Purpose: reference-state structure and inline helpers for frequency, sync mode/pair, enablement, and monitor status. Important symbols: `struct zl3073x_ref`, `zl3073x_ref_freq_get/set()`, `zl3073x_ref_sync_mode_get/set()`, `zl3073x_ref_is_diff()`, `zl3073x_ref_is_status_ok()`. Integration/risk: higher layers treat these helpers as authoritative hardware semantics; note that frequency is represented as base*mult*ratio and not stored directly.

## `sources/bpf-next/drivers/dpll/zl3073x/regs.h`
Purpose: complete register and bitfield map for the ZL3073x family, including mailbox windows and flash-mode registers. Important symbols/config: encoded register descriptor macros `ZL_REG[_IDX]`, topology limits (`ZL3073X_NUM_*`), all page/offset/size definitions, mode/state enums, and flash utility register definitions. Integration/risk: this is the binary-tooling/hardware ABI anchor for the whole driver; any mistaken offset/size/bit mask here invalidates every helper above it, so it is the highest-value file for auditing hardware correctness.

## `sources/bpf-next/drivers/dpll/zl3073x/spi.c`
Purpose: SPI transport probe wrapper mirroring the I2C variant. Important symbols/config: `zl3073x_spi_probe()`, `devm_regmap_init_spi()`, SPI and OF match tables, `module_spi_driver()`. Integration/risk: same architecture as `i2c.c`; risk is minimal beyond bus/regmap setup and correct device matching.

## `sources/bpf-next/drivers/dpll/zl3073x/synth.c`
Purpose: read-only synthesizer state fetch from control and synth mailbox registers. Important symbols: `zl3073x_synth_state_fetch()`, `zl3073x_synth_state_get()`, and the zero-denominator guard before using cached synth frequency. Integration/risk: synth state feeds output frequency calculations and DPLL-to-output routing; there is no setter here, so synths are treated as invariant topology/configuration from the driver’s perspective.

## `sources/bpf-next/drivers/dpll/zl3073x/synth.h`
Purpose: synthesizer state definition and inline helpers to derive attached DPLL, frequency, and enabled state. Important symbols: `struct zl3073x_synth`, `zl3073x_synth_dpll_get()`, `zl3073x_synth_freq_get()`, `zl3073x_synth_is_enabled()`. Integration/risk: tiny but foundational utility header for output registration and frequency computations; any math/bitfield mistake propagates broadly.
